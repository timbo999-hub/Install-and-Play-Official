# Install & Play - PS5 Linux

Created and developed by Timothy Dark.

Copyright (C) 2026 Timothy Dark.

## What is Install & Play?

Install & Play is a controller-driven gaming frontend designed
to bring the original physical-media console experience into
a unified Linux gaming environment.

The project combines original-disc recognition, direct-disc
playback, automated game installation, disc authentication,
game preservation and access to compatible modern gaming
services through a single console-style interface.

Install & Play is free software. It is an independent project
and is not affiliated with Sony, Microsoft, Nintendo, Sega
or the developers of the integrated emulators.

## Supported console systems

- PlayStation
- PlayStation 2
- PlayStation 3
- Sega Saturn
- Sega Mega CD / Sega CD
- Neo Geo CD
- PC Engine CD / TurboGrafx-CD
- Original Xbox
- Xbox 360
- Nintendo GameCube
- Nintendo Wii

Individual systems have different optical-drive, firmware,
BIOS and installation requirements.

PlayStation 3 support in this PS5 release focuses on
direct-disc playback through RPCS3.

## Additional gaming features

- Steam Big Picture integration
- Xbox Cloud Gaming integration
- Optional Samsung Gaming Hub integration
- DualSense controller navigation
- Optional automatic startup
- Optional external lighting controller support

Availability depends on hardware, software compatibility,
network connectivity and third-party service requirements.

## PS5 Linux requirements

Install & Play requires an existing compatible PS5 Linux
installation. It is not a PS5 jailbreak or Linux installer.

Development and validation have been performed using
Ubuntu 26.04.1 on compatible PS5 hardware.

Users must establish compatibility with their own PS5
firmware, Linux loader, kernel and hardware environment.

An internet connection is required during first-time Setup
to acquire supported third-party software and dependencies.

Suitable optical-drive hardware is required for the relevant
physical-media workflows. An external compatible OmniDrive
is required for supported proprietary-disc dumping workflows.

## First-time installation

Download and extract the complete Install & Play application
package into a suitable writable location.

Keep the supplied directory structure intact.

Before running first-time Setup, prepare the following
folders on the Ubuntu Desktop:

- BIOS & Firmware
- Videos Muted
- Videos With Sound

Populate these folders with the appropriate compatible files
that you are legally entitled to use.

Follow the official installation tutorial for the required
files, directory structure and Setup options.

Open the extracted Install & Play folder in the Ubuntu
file manager.

Locate:

    Install & Play Setup.sh

Right-click this file and select "Run as a Program".
A terminal window will open with the introductory Setup
instructions.

Press Enter when ready to begin Setup.

Setup may request administrative authorisation for system
dependencies, hardware permissions and selected optional
system configuration.

Read each prompt carefully before approving changes.

After completing Setup, fully shut down the PS5 and
boot back into Linux using your usual PS5 Linux boot method.

This allows hardware permissions and startup settings to
take effect.

## Physical-media installation and authentication

Supported original discs can be recognised and, where
applicable, installed into the local game library.

Some systems support direct-disc playback without requiring
a complete game installation.

For supported Original Xbox and Xbox 360 workflows, an
external compatible OmniDrive can be used for initial
installation. The PS5 internal optical drive can subsequently
authenticate supported original discs and launch their
installed copies.

Once the optical drive becomes quiet, conversion and game
preparation may continue for approximately 10 to 15 minutes
or longer, depending on the game and hardware.

This preparation normally occurs once per installed game.

Do not interrupt an active installation simply because
the optical drive has stopped making noise.

## Steam and modern gaming services

Steam first-time preparation requires internet access and
may appear inactive for several minutes while Steam prepares
or updates its environment.

After first-time preparation, Install & Play may return to
the frontend. Select Steam again to launch it normally.

Exit an active PC game normally before using the frontend
return shortcut from Steam.

Xbox Cloud Gaming requires a compatible account, service
availability and any applicable subscription.

Samsung Gaming Hub integration is optional and depends on
compatible television hardware, network configuration and
the television's current interface state.

## Known limitations

Install & Play does not guarantee compatibility with every
game, disc, optical drive, emulator or Linux configuration.

Emulator performance varies between individual games.

Some Xbox 360 games may require individual renderer or
configuration adjustments. GTA IV experienced complete
system hangs during D3D12 testing. A dedicated Vulkan
configuration provided a working alternative in testing.

Forced system shutdowns carry risks and should not be
considered a routine or inherently safe recovery method.

Third-party download availability can change. Software
acquisition may stop if an expected download fails integrity
verification.

Optional Samsung television integration has been tested
with a compatible Samsung Gaming Hub environment. Universal
television compatibility is not claimed.

## Physical-media ownership and preservation

Install & Play is intended for legitimate gaming and
personal preservation of physical media.

Users are responsible for obtaining and using games,
BIOS files, firmware, disc keys and other required material
in accordance with applicable law.

The project does not grant rights to copyrighted games,
proprietary firmware or other third-party material.

## Design Inspiration & Acknowledgements

During the early experimental stages of Install & Play,
the TITAN theme for Core Type R was used as an existing
frontend to demonstrate the original proof of concept.

PlayStation and PlayStation 2 entries were added to
demonstrate how the Install & Play physical-disc workflows
could operate.

Once the decision was made to develop Install & Play as
a publicly redistributable project, a new standalone C++
frontend was independently developed, replacing the
original experimental frontend.

TITAN provided visual inspiration for the wheel-based
navigation and downward menu transition, allowing video
content to take centre stage while retaining the selected
system's logo.

The current Install & Play frontend uses an independently
developed software implementation, wheel artwork and
integrated functionality, alongside third-party system
and service branding.

No TITAN code or artwork has knowingly been incorporated
into the current release candidate.

Install & Play has subsequently evolved into a distinct
project focused on original physical-media gaming,
automated installation, disc authentication, game
preservation and a unified multi-platform console experience.

This development progression is documented in the early development videos published on the official YouTube channel.

Special thanks to the creators of TITAN for providing the
original experimental platform and visual inspiration.

Install & Play is an independent project and is not
affiliated with or endorsed by TITAN or Core Type R.

## Software licensing

Original Install & Play software authored by Timothy Dark
is licensed under the GNU General Public License,
version 3 only (GPL-3.0-only).

Third-party software, libraries, artwork and other externally
sourced material retain their applicable licensing terms.

See:

- GPL-3.0.txt
- LICENSING.md
- Third_Party_Licences
- BUILD_INSTRUCTIONS.md

## Creator recognition

Install & Play has been independently developed by
Timothy Dark.

Creators producing videos, reviews, demonstrations or
sponsored content featuring Install & Play are encouraged
to credit the project and link to its official sources.

See ATTRIBUTION.md for the voluntary media attribution policy.

## Official links

YouTube:
https://youtube.com/@timdark9282

GitHub:
https://github.com/timbo999-hub/Install-and-Play-Official

Please use the official project sources for releases,
documentation and installation guidance.

## Official Installation & Setup Tutorial

Full step-by-step installation guide for PS5 Linux and Linux PC, including required desktop folders, firmware preparation and configuration.

[Watch the official Install & Play tutorial](https://youtu.be/Y2fsRtnMiJA)

## Desktop Folder Preparation

Before running Install & Play Setup, prepare the
following folders on your Linux desktop using
these exact names:

- `BIOS & Firmware`
- `Videos Muted`
- `Videos With Sound`
- `PS3 Keys`

Organise your BIOS and firmware files into the
appropriate console-specific subfolders, as
demonstrated in the official installation tutorial.

Supply the files required for the systems and
optional features you intend to use.

Install & Play does not distribute proprietary
BIOS, firmware, disc decryption keys or original
console startup videos.

A 1TB SSD is recommended. Extract the complete
Install & Play package to its intended permanent
storage location before running Setup.

[Watch the full installation tutorial](https://youtu.be/Y2fsRtnMiJA)
