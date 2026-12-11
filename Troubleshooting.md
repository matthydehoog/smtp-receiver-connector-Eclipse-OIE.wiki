# Troubleshooting

## Logging

- The **dashboard** shows the connection count, the mail being received, and in the connection log `Listening on 0.0.0.0:2587 (STARTTLS)` / `Stopped listening on port 2587`.
- Errors (keystore cannot be loaded, port in use, error while processing a mail) show in the dashboard and in `mirth.log`.
- Everything else is logged at INFO, which the default `rootLogger = ERROR` hides. To see failed logins, refused connections and the start-up line, add to `<OIE_HOME>/conf/log4j2.properties` and restart the engine:

```
logger.smtpreceiver.name = com.mirth.connect.connectors.smtpreceiver
logger.smtpreceiver.level = INFO
```

## Common problems

| Symptom | Cause and fix |
|---|---|
| Channel does not deploy | The message names the setting: no user while login is required, no keystore while TLS is on, a port in use, or a line in *Accepted recipients* that is not an address or `@domain` |
| SMTP Receiver missing from the connector list | Restart the OIE service after installing; restart the Swing client; Ctrl+F5 in the web administrator |
| MCAL: `Error verifying entry "META-INF/MANIFEST.MF"` | MCAL refuses self-signed jars. See [[Installation]] |
| Sender gets `550 5.1.1` | The recipient is not on [[Accepted recipients]]. Remember that `@domain` does not cover subdomains |
| Sender gets `538` | Login attempted without TLS while TLS is on. Use STARTTLS first |
| Sender gets `451` | The channel is stopped, or the message ended with ERROR. Check the channel's messages |
| Non-ASCII address garbled | The test script was saved without BOM on PowerShell 5.1, or the client did not send UTF-8. See [[International addresses (SMTPUTF8)\|International-addresses-(SMTPUTF8)]] |
| Mail arrived twice | At-least-once delivery after a `451`. See [[SMTP replies]] |

Check the port is listening: `Get-NetTCPConnection -State Listen -LocalPort 2587`.

Still stuck? [Open an issue](https://github.com/matthydehoog/smtp-receiver-connector-Eclipse-OIE/issues/new).
