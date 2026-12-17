# Signing certificate

Switchyard's executables and installer are signed with the project's own certificate. It is
self-signed: Windows cannot vouch for it, but you can check that a file you downloaded was
signed with it.

- Subject: `CN=Switchyard, O=Switchyard (self-signed)`
- SHA-1 thumbprint: `8FBD897C426950A02F65232DB0A6BB9124A67CEE`
- Valid until: 2029-12-17
- The certificate itself: [`switchyard-codesign.cer`](switchyard-codesign.cer)

To check a file: right-click it, Properties, Digital Signatures, Details, View Certificate,
Details, Thumbprint. Or in PowerShell:

```
(Get-AuthenticodeSignature .\Switchyard_x.y.z_x64-setup.exe).SignerCertificate.Thumbprint
```

Updates are checked separately: an installed copy only accepts an update signed with the
project's update key, whatever it was downloaded from.
