# Switchyard releases

Installers and update files for Switchyard, a Windows app that lets coding agents hand work
to each other and shows what each one is doing.

## Install

Download `Switchyard_<version>_x64-setup.exe` from the
[latest release](../../releases/latest) and run it. Windows 10 or 11, 64-bit. It installs for
the current user, without administrator rights.

The installer is signed with the project's own certificate, which Windows does not know, so
SmartScreen asks for confirmation the first time: choose "More info", then "Run anyway".
To check a download yourself, compare the certificate thumbprint in the file's
Properties > Digital Signatures with the one in `CERTIFICATE.md` here.

## Updates

Installed copies look here for updates (`latest.json`) and only accept files signed with
the project's update key.
