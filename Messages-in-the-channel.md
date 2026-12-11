# Messages in the channel

Choose the *Message format* in the source settings, and the matching source data type.

| Message format | Source data type | You get |
|---|---|---|
| Plain text (RFC 822) | RAW | The mail exactly as sent, CRLF line endings, dots and 8-bit data intact |
| JSON | JSON | The mail taken apart: `envelope`, `subject`, `from`, `to`, `cc`, `text`, `html`, `attachments`, all headers |
| XML | XML | The same as JSON, as XML |

Full examples of the JSON and XML are in the [README](https://github.com/matthydehoog/smtp-receiver-connector-Eclipse-OIE#message-formats-json-and-xml).

## Reading JSON in a transformer

```javascript
var subject = msg['subject'];
var sender  = msg['from'][0]['address'];
for (var i = 0; i < msg['attachments'].length; i++) {
  var att = msg['attachments'][i];   // att['filename'], att['contentType'], att['content'] (Base64)
}
```

The `envelope` (`mailFrom`, `rcptTo`, `user`, `authentication`, `clientIp`, `helo`, `tls`) is what the SMTP conversation said. It can differ from the headers: Bcc recipients are only in the envelope.

If a mail cannot be parsed, `parseError` is set and `text` holds the raw mail, so nothing is lost.

With very large attachments, switch *Attachment content* off: Base64 makes the message a third bigger than the mail.

## Source map

Available in every format, e.g. `sourceMap.get('mailFrom')`:

| Key | Value |
|---|---|
| `remoteAddress`, `remotePort` | The client |
| `localAddress`, `localPort` | The address that was connected to |
| `helo` | Name given in HELO/EHLO |
| `mailFrom` | Envelope sender as written (empty for a bounce) |
| `rcptTo` | Envelope recipients, comma-separated (only accepted ones) |
| `authUser` | User who logged in, or empty |
| `tls` | `true` when encrypted |
| `smtpUtf8` | `true` when sent with `SMTPUTF8` (2.1.0+) |
