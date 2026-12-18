# Switchyard releases

Installers and update files for Switchyard, a Windows app that lets coding agents hand work
to each other and shows what each one is doing, with an Android app to follow along.

## Install

Download `Switchyard_<version>_x64-setup.exe` from the
[latest release](../../releases/latest) and run it. Windows 10 or 11, 64-bit. It installs for
the current user, without administrator rights.

The installer is signed with the project's own certificate, which Windows does not know, so
SmartScreen asks for confirmation the first time: choose "More info", then "Run anyway".
To check a download yourself, compare the certificate thumbprint in the file's
Properties > Digital Signatures with the one in `CERTIFICATE.md` here.

## Android app

The installer carries the Android app, and your computer hands it to your phone: in
Switchyard open Settings, turn on the phone page and pair a phone, then follow the page it
shows. `Switchyard.apk` is also attached to each release. Android 11 or later; the phone
reaches the computer over Tailscale.

## Updates

Installed copies look here for updates (`latest.json`), only accept files signed with the
project's update key, and install a newer version by themselves when no task is running.
The Android app shows what the computer serves, so it follows along; when the app itself
has a newer version, it offers it.
