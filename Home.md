# SMTP Receiver for Eclipse OIE

**SMTP Receiver** is a source connector for [Eclipse Open Integration Engine](https://openintegrationengine.org/) that runs an SMTP server inside a channel. Mail sent to it reaches the channel as plain text (exactly as sent) or as JSON or XML with subject, sender, recipients, text, HTML and attachments taken apart.

**Current version: 2.1.0**, for OIE 4.6.0 and 4.7.0. [Download it from Releases](https://github.com/matthydehoog/smtp-receiver-connector-Eclipse-OIE/releases/latest).

> Community extension. It is not part of, or endorsed by, the Eclipse OIE project.

## New in 2.1.0

- **[[Accepted recipients]]**: an allow-list of addresses and `@domain` entries, so mail sent to the receiver by mistake is refused with `550 5.1.1`.
- **[[International addresses (SMTPUTF8)|International-addresses-(SMTPUTF8)]]**: addresses such as `jürgen@example.de` and raw UTF-8 headers arrive intact; new source map key `smtpUtf8`.
- Releases are built, tested and signed by GitHub Actions.

## Pages

| Page | What it covers |
|---|---|
| [[Installation]] | Installing and upgrading, the Community Store, Administrator launchers and the signed jars |
| [[Configuration]] | Every setting, with examples for common setups |
| [[Accepted recipients]] | Limiting which addresses the receiver accepts |
| [[International addresses (SMTPUTF8)\|International-addresses-(SMTPUTF8)]] | Non-ASCII addresses and headers |
| [[Messages in the channel\|Messages-in-the-channel]] | Plain text, JSON, XML and the source map |
| [[SMTP replies]] | What the sender gets back, and when |
| [[Testing]] | Sending test mail from Windows PowerShell |
| [[Troubleshooting]] | Logging, common errors and how to fix them |
| [[Release history\|Release-history]] | All versions and what changed |

The [README](https://github.com/matthydehoog/smtp-receiver-connector-Eclipse-OIE#readme) is the complete reference; the [development guide](https://github.com/matthydehoog/smtp-receiver-connector-Eclipse-OIE/blob/main/docs/development.md) is for people who build or change the connector.
