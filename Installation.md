# Installation

## Install

1. Download `smtp-receiver-connector-<version>.zip` from [Releases](https://github.com/matthydehoog/smtp-receiver-connector-Eclipse-OIE/releases/latest), or install **SMTP Receiver** from the [OIE Community Store](https://github.com/gibson9583/oie-community-store).
2. In the Administrator: **Settings → Extensions → Install Extension**, choose the zip, then restart the OIE service.
3. Restart the Swing client. In the web administrator, do a hard refresh (Ctrl+F5).
4. Create a channel and choose **SMTP Receiver** as the source connector type. See [[Configuration]].

If the installer refuses because the extension already exists, uninstall the old version first and restart.

Each release attaches a `.sha256` next to the zip. To check the download in PowerShell:

```powershell
(Get-FileHash .\smtp-receiver-connector-2.1.0.zip -Algorithm SHA256).Hash
```

## Upgrade

Replace the extension with the new zip and restart the OIE service. Channel settings are kept.

Upgrading to 2.1.0: existing channels keep accepting every recipient until you fill in [[Accepted recipients]].

## Supported OIE versions

| Connector | OIE |
|---|---|
| 2.0.2 and later | 4.6.0, 4.7.0 |
| 2.0.1 and earlier | 4.6.0 |

OIE only loads an extension that lists its **exact** version, so a new OIE release needs a new connector release.

## Administrator launchers and signed jars

Since 2.0.3 the jars are signed with a self-signed X Connections code-signing certificate.

- **OIE launcher and BridgeLink launcher**: don't check signatures. Recommended.
- **Mirth Connect Administrator Launcher (MCAL)**: refuses self-signed jars with
  `Error verifying entry "META-INF/MANIFEST.MF" in JAR file smtpreceiver-client.jar`.
  To allow them, add this line to `launcher.vmoptions` in `C:\Program Files\Mirth Connect Administrator Launcher` (needs administrator rights) and restart MCAL:

  ```
  -Dallow-self-signed
  ```

  Or start MCAL with `--allow-self-signed` (`-k`). This trusts any self-signed jar from any server, so only use it with servers you trust. Versions before 2.0.3 are unsigned and fail in MCAL even with this option.
