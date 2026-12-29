# Fallout4-RT-GOG-Installer
# Fallout 4 RT – GOG Automated Installer v1.0 Beta 1

An unofficial automated installer designed to simplify the installation of Fallout 4 RT for owners of the GOG Game of the Year Edition.

The installer handles dependency downloads, compilation, executable validation, backups and deployment automatically once the required build tools are installed.

## Features

- Native DirectX 12 rendering
- Ray-traced shadows and indirect lighting
- Optional ray-traced reflections and ambient occlusion
- NVIDIA DLSS Super Resolution
- NVIDIA Ray Reconstruction
- NVIDIA DLSS Frame Generation
- NVIDIA Reflex
- Automatic game and save backups
- Separate installation that preserves your original game
- Built-in verification and restoration options

## Requirements

- Fallout 4 GOTY – GOG Edition (English, version 1.10.163.0)
- Windows 10/11 64-bit
- DXR 1.1 compatible graphics card
- NVIDIA RTX GPU for NVIDIA-specific features
- Approximately 70 GB of additional free storage
- Internet connection

## Required Downloads

Install the following before running the installer:

- [Visual Studio 2022 Build Tools](https://aka.ms/vs/17/release/vs_BuildTools.exe)
- [PowerShell 7](https://learn.microsoft.com/en-us/powershell/scripting/install/install-powershell-on-windows)
- [Python 3.12](https://www.python.org/ftp/python/3.12.10/python-3.12.10-amd64.exe)
- [Git for Windows](https://git-scm.com/download/win)
- [7-Zip](https://www.7-zip.org/)

IMPORTANT: During Visual Studio installation, select Desktop development with C++, including MSVC v143 x64/x86 and Windows 11 SDK (10.0.26100).

## Installation Instructions

1. Install a clean copy of Fallout 4 GOTY through GOG.
2. Launch the original game once, reach the main menu and exit.
3. Download Fallout4RT-GOG-Installer-beta1.zip from Assets below.
4. Extract the ZIP to a separate folder such as C:\F4RT.
5. Run START.cmd.
6. Press P to check prerequisites.
7. Reopen START.cmd and press 1 to install.
8. Wait for compilation and installation to finish.
9. Reopen START.cmd and press 2 to play.

If automatic game detection fails, use option 8 to manually select your GOG installation folder.

Installation took approximately 20 minutes during testing. Download speeds and hardware will affect installation time.

## Graphics Settings

RT settings are located under Settings > Display in-game.

Settings marked (restart) require restarting the game.

Frame Generation, ray-traced reflections and standalone ambient occlusion are disabled by default and can be configured through the Display menu.

## Testing

Successfully tested on an RTX 4090 system at 4K resolution.

- All 16 executable validation checks passed.
- All 189 lighting shaders compiled successfully.
- DirectX 12, ray tracing, DLSS, Ray Reconstruction and Frame Generation verified in-game.
- Fresh installation, verification and restoration tested successfully.

Other hardware configurations remain unverified.

## Known Issues

- Ray-traced reflections may cause shimmering on certain materials.
- Initial shader compilation may cause temporary stuttering.
- Steam editions are unsupported by this installer.
- Mod compatibility is untested.
- A shutdown crash occurred during one earlier test.

## Important Information

This is a beta release. Back up your saves and start a new game when testing.

This installer does not contain Fallout 4 game files, modified game executables or proprietary SDK binaries. You must own a legitimate compatible copy of Fallout 4.

No DRM removal or executable validation bypass is included.

## Credits

All credit for the original renderer and underlying development belongs to the respective developers.

- [Fallout 4 RT – theSchizz92](https://github.com/theSchizz92/Fallout4-RT)
- [Fallout 4 Decompilation – momusdigital](https://github.com/momusdigital/f4_decomp)
- [Fallout 4 Executable Builder – momusdigital](https://github.com/momusdigital/f4_decomp_exe)
- [NVIDIA DLSS](https://github.com/NVIDIA/DLSS)
- [NVIDIA NVAPI](https://github.com/NVIDIA/nvapi)

This project provides installation automation and is not officially affiliated with the original developers, Bethesda, GOG or NVIDIA.

## Feedback

Please report bugs through the Issues tab, including your hardware specifications, installation stage and relevant error messages. Remove personal information from logs before sharing.
