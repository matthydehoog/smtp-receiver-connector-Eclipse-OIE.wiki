# International addresses (SMTPUTF8)

*New in 2.1.0.* The receiver supports internationalized email (RFC 6531 and RFC 6532), so addresses and headers with non-ASCII characters, such as `jürgen@example.de` or `用户@例子.广告`, arrive intact.

## How it works

- `EHLO` announces `SMTPUTF8`, and `MAIL FROM:<jürgen@example.de> SMTPUTF8` is accepted.
- Non-ASCII addresses arrive unchanged in the source map (`mailFrom`, `rcptTo`) and in the JSON/XML `envelope`. Command lines are read as UTF-8 when they are valid UTF-8, so this also works for clients that leave out the parameter.
- Headers in raw UTF-8 are read as UTF-8 in the JSON and XML formats. Raw ISO-8859-1 headers keep working as before; encoded headers (`=?UTF-8?Q?...?=`) are decoded as always.
- Source map key **`smtpUtf8`**: `true` when the client sent the mail with the `SMTPUTF8` parameter.

```javascript
if (sourceMap.get('smtpUtf8') == 'true') {
  logger.info('International mail from ' + sourceMap.get('mailFrom'));
}
```

*Accepted recipients* compares international addresses the same way, ignoring case.

## Testing from Windows

PowerShell's `Send-MailMessage` refuses non-ASCII addresses, so use the raw SMTP script on the [[Testing]] page. On Windows PowerShell 5.1, save the `.ps1` as **UTF-8 with BOM**, or the `ü` becomes garbage before it is sent.
