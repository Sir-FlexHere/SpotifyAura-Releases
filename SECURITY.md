# Security

Download setup and its checksum from the same [public GitHub release](https://github.com/Sir-FlexHere/SpotifyAura-Releases/releases). An optional administrator or maintainer can compare the SHA-256 shown by Windows PowerShell’s Get-FileHash with SHA256SUMS.txt. The program can be installed without running commands.

Aura Manager checks a detached manifest signature using a pinned Aura public key. It validates version, channel, expiry, and the package’s SHA-256 and size. If release metadata requires Authenticode, Windows must also recognize the signer as trusted and the certificate must match the manifest.

The 3.4.1 Beta installer is unsigned for Windows. The Aura manifest signature authenticates in-app updates. Windows Authenticode and SmartScreen publisher reputation are separate.

For security-sensitive problems, ask for a private contact through a brief [GitHub issue](https://github.com/Sir-FlexHere/SpotifyAura-Releases/issues/new) without including vulnerability details, passwords, or diagnostic files.
