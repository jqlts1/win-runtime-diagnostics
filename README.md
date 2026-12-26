# Windows Runtime & DLL Diagnostic Command Builder

Open-source browser-based PowerShell & Winget diagnostic command builder for troubleshooting Windows 10/11 Visual C++ Redistributable, Universal CRT, DirectX, and legacy runtime errors (`0xc000007b`, `vcruntime140.dll`, `msvcp140.dll`, `api-ms-win-crt-runtime-l1-1-0.dll`, `msvbvm50.dll`, `discord_game_sdk.dll`) safely without untrusted loose binaries.

Live Web Tool: **https://jqlts1.github.io/win-runtime-diagnostics/**

## Features
- **One-click PowerShell Authenticode & SHA-256 verification** (`Get-AuthenticodeSignature` & `Get-FileHash`)
- **Dual-architecture (`x86` + `x64`) Winget Visual C++ repair scripts**
- **Event ID 1000 faulting module query & DISM / SFC health check generator**
- **Visual C++ (2005–2022) version-to-DLL reference matrix (`System32` vs `SysWOW64`)**

## License
MIT
