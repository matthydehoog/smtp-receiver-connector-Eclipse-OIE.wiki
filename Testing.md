# Testing

## Send-TestMail.ps1

[`examples/Send-TestMail.ps1`](https://github.com/matthydehoog/smtp-receiver-connector-Eclipse-OIE/blob/main/examples/Send-TestMail.ps1) sends one mail with .NET's `SmtpClient`:

```powershell
.\Send-TestMail.ps1 -Port 2525 -Credential (Get-Credential mirth)
.\Send-TestMail.ps1 -Port 2525 -NoLogin                                     # login off
.\Send-TestMail.ps1 -Port 587 -Tls -Credential (Get-Credential mirth)       # STARTTLS
.\Send-TestMail.ps1 -Port 2525 -NoLogin -To wrong@example.org               # test Accepted recipients
```

## Raw SMTP from PowerShell

To see every reply, or to test non-ASCII addresses (which `Send-MailMessage` and `SmtpClient` refuse), talk SMTP directly. Save as `Test-Smtp.ps1`, **UTF-8 with BOM** on PowerShell 5.1. This version is for a receiver with login off and no TLS:

```powershell
param([string]$Server = 'localhost', [int]$Port = 2525,
      [string]$From = 'jürgen@example.de', [string[]]$To = @('intake@example.org'))

$utf8 = New-Object System.Text.UTF8Encoding $false
$client = New-Object System.Net.Sockets.TcpClient($Server, $Port)
$stream = $client.GetStream()
$reader = New-Object System.IO.StreamReader($stream, $utf8)
$writer = New-Object System.IO.StreamWriter($stream, $utf8)
$writer.NewLine = "`r`n"; $writer.AutoFlush = $true

function Read-Reply { do { $l = $reader.ReadLine(); Write-Host "S: $l" } while ($l -match '^\d{3}-'); $l }
function Send-Line($line) { Write-Host "C: $line"; $writer.WriteLine($line); Read-Reply }

[void](Read-Reply)
[void](Send-Line 'EHLO test.local')
[void](Send-Line "MAIL FROM:<$From> SMTPUTF8")
foreach ($r in $To) { [void](Send-Line "RCPT TO:<$r>") }
if ((Send-Line 'DATA') -notmatch '^354') { [void](Send-Line 'QUIT'); $client.Close(); return }
$writer.WriteLine("From: <$From>")
$writer.WriteLine("To: <$($To -join '>, <')>")
$writer.WriteLine('Subject: Grüße aus PowerShell')
$writer.WriteLine('Content-Type: text/plain; charset=UTF-8')
$writer.WriteLine('')
$writer.WriteLine('Hallo, dies ist ein Test.')
[void](Send-Line '.')
[void](Send-Line 'QUIT')
$client.Close()
```

Examples:

```powershell
.\Test-Smtp.ps1 -Port 2525                                            # expect 250 and SMTPUTF8 in the EHLO list
.\Test-Smtp.ps1 -Port 2525 -To intake@example.org,wrong@example.org   # expect 550 5.1.1 for the second
.\Test-Smtp.ps1 -Port 2525 -To wrong@example.org                      # expect 550 5.1.1, then 554 5.5.1 at DATA
```

Avoid Windows `telnet`: it sends extra bytes that the server answers with `500`.

## Testing a pull request build

Each pull request's build attaches an unsigned zip: open the PR, **Checks → Build → Artifacts → smtp-receiver-unsigned**, then install it as in [[Installation]].
