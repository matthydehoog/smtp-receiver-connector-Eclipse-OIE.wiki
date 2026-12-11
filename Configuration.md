# Configuration

The settings appear in the Source tab of the channel, in both the Swing client and the web administrator.

| Setting | Meaning | Default |
|---|---|---|
| Local Address / Local Port | Where to listen. Templates such as `${smtpPort}` work | all interfaces, `2525` |
| Hostname | Name in the greeting. Empty: the name of this machine | *(empty)* |
| Require login | Only accept mail from clients that log in. **Switch this off only on a network you trust** | on |
| Users | One `username:password` per line. `#` starts a comment; the password may contain colons | *(empty)* |
| Accepted recipients | Allow-list of addresses and `@domain` entries. See [[Accepted recipients]] | *(empty: accept all)* |
| TLS | `None`, `STARTTLS` (usually port 587 or 25) or `Implicit TLS` (usually port 465) | None |
| Keystore file / password / key password / type | Server certificate and private key. Types `PKCS12`, `JKS`, `JCEKS` | PKCS12 |
| Max message size (MB) | Larger mails get `552`. 0 = no limit | 25 |
| Max connections | More clients get `421` | 10 |
| Max recipients | Per mail. More get `452` | 100 |
| Timeout (seconds) | Silent clients are disconnected | 120 |
| Message format | `Plain text (RFC 822)`, `JSON` or `XML`. See [[Messages in the channel\|Messages-in-the-channel]] | Plain text |
| Attachment content | JSON/XML: include attachments as Base64, or only name, type and size | Yes |
| Character set | Plain text: how bytes become text. JSON/XML: for parts that name no character set | UTF-8 |

The channel does not deploy, and says why, when login is required but no user is defined, when TLS is on without a keystore, or when a line of *Accepted recipients* is not an address or `@domain`.

The channel's usual *Source Settings* (queue, response, processing threads) also apply.

## Common setups

**Internal intake for one mailbox, with login and STARTTLS**

- Local Address: a specific internal interface; Local Port: `587`
- Require login: on; Users: `scanner:<password>`
- Accepted recipients: `intake@example.org`
- TLS: `STARTTLS`, with a PKCS12 keystore
- Message format: `JSON`, source data type JSON

**Devices on a closed network that cannot log in**

- Require login: off (only on a trusted, firewalled network)
- Accepted recipients: `@lab.example.org`
- Message format: `Plain text`, source data type RAW

## Security checklist

- Bind to an internal address and firewall the port; never expose it directly to the internet.
- Keep login and TLS on. With TLS on, a login over an unencrypted connection is refused. Only TLS 1.2 and 1.3 are enabled.
- Fill in *Accepted recipients* so stray mail is refused.
- Passwords are stored in the channel; anyone who can export the channel can read them.
