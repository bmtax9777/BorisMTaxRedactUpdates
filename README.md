# BorisMTax Redact Desk: updates

This repository holds **only signed installer releases** of BorisMTax Redact Desk, so that staff PCs can update
automatically. It contains **no source code and no client data**. The app's source is kept in a separate private
repository.

## Installing (once per PC)

1. An administrator installs the firm's code-signing certificate on the PC (see the firm's install checklist).
2. Download `RedactDesk.appinstaller` from the [latest release](../../releases/latest) and open it, then choose
   **Install**.

After that, Windows checks this repository for a newer version each time the app opens (and every 8 hours) and
installs it automatically. Windows refuses any package that isn't signed with the firm's certificate.

The app itself never connects here: Windows' App Installer does the checking.
