# ARUP Universal

One Windows app for the ARUP project team: Site Monitor, Daily Report (PMS Desk), PPC Importer and Access Manager in one window.

This repository holds **releases only**. The source code is not published here.

## Install / update

- Download `ARUP-Universal.exe` from the [latest release](../../releases/latest) and run it. It needs Windows 10/11 and the Microsoft Edge WebView2 Runtime.
- The app updates itself. It checks the project server first. When the server can't be reached, it uses the latest release here.

## Integrity

Every release has a `manifest.json` with the SHA-256 and an RSA signature of the exe.
The app installs an update only when both match the publisher key built into it. Any other file is refused.

## Use

You need an account from the project's Access Manager. Without one, the app opens only to its sign-in screen.
