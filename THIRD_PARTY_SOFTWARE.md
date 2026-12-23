# Install & Play — Third-Party Software

Install & Play
Created by Timothy Dark
Copyright (C) 2026 Timothy Dark

## Scope

Install & Play's original application code is released
under GPL-3.0-only.

Third-party software remains subject to its own applicable
licences, copyright notices and redistribution conditions.

The original application licence does not replace or
override third-party licences.

This document records the principal bundled third-party
software and its associated source provenance.

Original third-party licence documents are retained in
the Third_Party_Licences directory.

The accompanying source distribution contains collected
source archives, provenance records and supporting
documentation.

## Modified SwanStation

Upstream project:
https://github.com/libretro/swanstation

Recorded upstream revision:
e436e9b85374def58d211df7f78880f0f4a917b4

SwanStation is distributed under its applicable GPL
licence and associated third-party component licences.

Install & Play uses a modified SwanStation build to
support its optical-disc workflows.

The accompanying SwanStation source collection includes:

- SwanStation_Modified_Source.tar.gz
- InstallAndPlay_Modifications.patch
- BUILD_INSTRUCTIONS.txt
- Original_Build_Configuration.txt
- Original_Link_Command.txt
- Original_README.md
- Upstream_Revision.txt
- Source_Manifest.txt
- SHA256SUMS
- LICENSE
- Original_Licences directory

The modified source archive already incorporates the
recorded Install & Play modifications.

The separate patch documents those modifications and
should not be applied a second time to the modified
source archive.

Independent build reproducibility has not been confirmed.

## Wine 11.19 Staging

Upstream projects:
https://www.winehq.org/
https://github.com/wine-staging/wine-staging
https://github.com/Kron4ek/Wine-Builds

Install & Play includes a portable Wine runtime used
by its ImgBurn integration.

The collected source materials include:

### Wine 11.19

Archive: wine-11.19.tar.xz

Source:
https://dl.winehq.org/wine/source/11.x/wine-11.19.tar.xz

SHA256:
4820066eda68e553d330239ffc628164a348d1c623e49d058e011c5a7cda95f1

### Wine Staging 11.19

Archive: wine-staging-11.19.tar.gz

Recorded source revision:
766285c4fc8fcf92e9d7c76f5f8a5f5d65d3fb5f

SHA256:
5490798b98aac027198fc57908d53b9c70499a8869ed804416d0071d9613ac1e

### Kron4ek Wine-Builds

Archive: Kron4ek-Wine-Builds-11.19.tar.gz

Recorded build repository revision:
8bcb6d16ee58ea012034ae84018bce56ad9637a5

SHA256:
21aa142c1d1adc8011b97d48b00732a006b1653c53854e8cc299d9c5663ee643

Wine's original LGPL licence documentation, authorship
information and additional third-party notices are retained.

Wine Staging and Kron4ek Wine-Builds documentation and
licences are also retained.

The collected source and build materials are supplied
alongside the application distribution.

Exact reproduction of the distributed runtime from
these materials has not been independently verified.

ImgBurn itself is acquired separately during Setup
and is not bundled with this application distribution.

## DXVK 3.1.1

Upstream project:
https://github.com/doitsujin/dxvk

Recorded source revision:
b1a1c99ab52b687cf950d62c88bc2fa316b41663

DXVK graphics translation components are included
for the Xenia runtime integration.

The source collection includes the recorded repository
revision and its pinned source submodules.

Original licence documents, including relevant
third-party component notices, are retained.

Detailed source provenance is recorded in the
Xenia_Graphics_Source and Xenia_Graphics_Licences
collections.

## VKD3D-Proton 3.0.1

Upstream project:
https://github.com/HansKristian-Work/vkd3d-proton

Recorded source revision:
3b10bd7a7ec6a7347e616cf8bea59333afec2255

VKD3D-Proton graphics translation components are included
for the Xenia runtime integration.

The source collection includes the recorded repository
revision and its pinned source submodules.

Original licence, copying and authorship documents
are retained.

Detailed source provenance is recorded in the
Xenia_Graphics_Source and Xenia_Graphics_Licences
collections.

Independent reproduction of the distributed graphics
binaries has not been confirmed.

## extract-xiso

Upstream project:
https://github.com/XboxDev/extract-xiso

Bundled executable version:
v2.7.1 (01.11.14) for linux

Executable SHA256:
db9e2314bedf04437a40a2170432d67cb849fe3ea92a355b8e6917f6b413ae96

Recorded candidate source revision:
3f5b62cfe68f000b0e3c8a30104973f3a297948e

The exact binary-to-source revision has not been
conclusively established.

The executable is distributed subject to its original
Modified Berkeley Software License.

The original licence, README and advertising
acknowledgement are retained.

Original acknowledgement:

This product includes software developed by in <in@fishtank.com>.

## Independently acquired software

Other supported emulators and tools are acquired from
their respective upstream distribution locations
during Setup.

Acquisition scripts record approved versions, download
locations and applicable integrity checks.

Original upstream documentation is retained as
provided by the acquisition process.

RetroArch artwork, themes and fonts are acquired
directly from the official RetroArch release archive.

The nine non-commercial RetroArch menu sound
recordings are excluded from fresh asset acquisition.

See LICENSING.md for additional artwork, branding
and RetroArch asset information.

## Source availability

The accompanying source distribution and applicable
licence documents are intended to be made available
alongside the Install & Play application release
through its official GitHub repository:

https://github.com/timbo999-hub/Install-and-Play-Official

The recorded source revisions and collected materials
do not constitute a claim of independently verified
build reproducibility or blanket legal clearance.

All third-party copyright and ownership remain with
their respective rights holders.
