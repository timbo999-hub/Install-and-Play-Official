# Install & Play - Linux Build Instructions

Copyright (C) 2026 Timothy Dark
Original project software: GPL-3.0-only.

## Build environment

The distributed frontend and Xbox Cloud controller-exit
executables identify their compiler as:

GCC 15.2.0 (Ubuntu 15.2.0-16ubuntu1)

The frontend targets Linux x86-64 and uses SDL2, SDL2_image
and GStreamer.

Development requirements include:

- GCC C++ compiler
- Linux development headers
- C++ standard library development headers
- pkg-config
- SDL2 development libraries
- SDL2_image development libraries
- GStreamer 1.0 development libraries
- GStreamer base plugins development libraries

These are development requirements, not instructions to
modify an existing working Install & Play installation.

## Main frontend

From the distribution root, enter the directory:

    InstallAndPlay_PS5_Concept/Linux Build 2 — Development and testing

The active frontend entry point is:

    main_STAGE19_UNIVERSAL_TV_V4_NEW.cpp

Its local header dependencies are supplied alongside it.

Provisional build command:

    g++ -std=c++17 -O2 -pthread main_STAGE19_UNIVERSAL_TV_V4_NEW.cpp -o installandplay-frontend-local-build $(pkg-config --cflags --libs sdl2 SDL2_image gstreamer-1.0 gstreamer-app-1.0 gstreamer-video-1.0)

The separate output filename protects the distributed
working executable from accidental replacement.

## Xbox Cloud controller-exit utility

From the distribution root, enter:

    InstallAndPlay_PS5_Concept/assets/Tools/XboxCloud

Source files:

- XboxCloud_ControllerExit_V1_NEW.cpp
- NintendoDualSenseExit_Cloud_V1_NEW.h

Provisional build command:

    g++ -std=c++17 -O2 -pthread XboxCloud_ControllerExit_V1_NEW.cpp -o XboxCloud_ControllerExit-local-build

## Supporting scripts

The project includes shell and Python scripts for setup,
software acquisition, hardware configuration, startup,
storage management and supporting runtime workflows.

These scripts do not require C++ compilation.

The PS5 release setup entry point is:

    Launch_Setup_STAGE19_NEW.sh

This invokes the Stage 19 V48 setup workflow.

## Build verification limitations

The compiler identity and linked runtime libraries were
inspected directly from the distributed executables.

The exact historical compiler command lines, optimisation
flags and C++ standard were not recovered.

The commands above are reconstructed build instructions
and have not yet been independently compilation-tested.

A successful rebuild or byte-identical reproduction of
the distributed executables is not claimed.

The distributed working executables should be preserved
until any replacement build has been independently tested.

## Third-party software

These instructions concern original Install & Play code.
Third-party components have separate licences, source
information and build requirements.

See LICENSING.md and Third_Party_Licences.
