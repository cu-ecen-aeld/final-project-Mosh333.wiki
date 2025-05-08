# Buildroot Gameboy Advance Emulator Console

<p align="center">
  <img src="https://github.com/user-attachments/assets/1e37ea69-7f83-4bc4-889a-0cbf451a9b58" width="400">
</p>


# Overview
During my childhood, I spent countless hours playing Game Boy Advance games, and I believe this project offers a unique opportunity to showcase Buildroot's ability to create a custom embedded Linux OS for Game Boy Advance emulation—while also making full use of the Raspberry Pi hardware I have on hand!

* The goal of this project is to develop a full [Game Boy Advance](https://en.wikipedia.org/wiki/Game_Boy_Advance) console gaming experience on the Raspberry Pi 3B+ platform
* The display will be a 21.5 inch, 1080p HDMI monitor with a built-in speaker
* The controller will be a [8BitDo Ultimate C 2.4G Wireless Controller](https://www.8bitdo.com/ultimate-c-2.4g-wireless-controller/), which is compatible with Windows, Android, and Raspberry Pi
* A standard keyboard and mouse will be used to navigate and configure the system

<hr>


### Project Diagram
<!-- ![ecea_5307_project_diagram drawio](https://github.com/user-attachments/assets/f8c93a7d-e04d-49b7-830c-b5e587af7dd0) -->
![ecea_5307_project_diagram drawio](https://github.com/user-attachments/assets/f70daa91-8ae8-4542-be66-f78c50a78858)


# Target Build System
Buildroot

# Hardware Platform
This project will utilize a Raspberry Pi 3 B+ since it was available on hand and due to its compatibility with Buildroot and since it has Wifi built-in. It will interface with an 8BitDo Ultimate C 2.4G Wireless Controller and the Raspberry Pi will be hooked up to a 1080p monitor with built-in speakers via HDMI.

See [Supported Hardware](https://github.com/cu-ecen-aeld/aesd-assignments/wiki/Supported-Hardware-Platforms) for a list of supported hardware.


# Open Source Projects Used

```
$ make show-targets
alsa-lib alsa-utils brcmfmac_sdio-firmware-rpi busybox dejavu dropbear e2fsprogs elfutils eudev evtest expat ffmpeg fontconfig freetype gcc-final glibc host-acl host-attr host-autoconf host-automake host-blake3 host-ccache host-cmake host-dosfstools host-e2fsprogs host-eudev host-fakeroot host-genimage host-hiredis host-kmod host-libtool host-libzlib host-m4 host-makedevs host-mkpasswd host-mtools host-patchelf host-pkgconf host-skeleton host-tar host-util-linux host-xxhash host-zlib host-zstd hwdata ifupdown-scripts initscripts iw json-c kmod libdisplay-info libdrm libedit libegl libepoxy libevdev libexif libgbm libgl libgles libglew libglu libnl libopenssl libpciaccess libpng libpthread-stubs libxcb libxcrypt libxkbcommon libzip libzlib linux linux-headers lua luainterpreter matchbox matchbox-lib mcookie mesa3d mesa3d-demos mgba mgba_menu minizip minizip-zlib mtdev ncurses openssl pcre2 pixman qt5base qt5multimedia qt5script qt5svg readline rpi-firmware sdl2 sdl2_gfx sdl2_image sdl2_mixer sdl2_net sdl2_ttf skeleton skeleton-init-common skeleton-init-sysv sqlite toolchain toolchain-buildroot udev urandom-scripts util-linux util-linux-libs wget wireless_tools wpa_supplicant xapp_xauth xapp_xinit xapp_xkbcomp xcb-proto xcb-util xcb-util-image xcb-util-keysyms xcb-util-renderutil xcb-util-wm xdata_xbitmaps xdriver_xf86-input-evdev xdriver_xf86-video-fbturbo xfont_encodings xfont_font-alias xfont_font-cursor-misc xfont_font-misc-misc xfont_font-util xkeyboard-config xlib_libICE xlib_libSM xlib_libX11 xlib_libXau xlib_libXcursor xlib_libXdamage xlib_libXdmcp xlib_libXext xlib_libXfixes xlib_libXfont2 xlib_libXft xlib_libXi xlib_libXinerama xlib_libXmu xlib_libXrandr xlib_libXrender xlib_libXres xlib_libXt xlib_libXxf86vm xlib_libfontenc xlib_libxcvt xlib_libxkbfile xlib_libxshmfence xlib_xtrans xorgproto xserver_xorg-server xutil_util-macros zlib zziplib rootfs-ext2 rootfs-tar
```

For a complete list of open source projects used, please look at the [menuconfig file](https://github.com/cu-ecen-aeld/final-project-Mosh333/blob/main/board/gba_emulator/configs/gba_emulator_custom_defconfig_final) and [linux-menuconfig file](https://github.com/cu-ecen-aeld/final-project-Mosh333/blob/main/board/gba_emulator/linux.config) for all open source software used to complete this project.

This project will utilize the following open-source projects beyond the base Buildroot packages:

1. **mGBA** – Game Boy Advance Emulator  
   - **Repository**: [https://github.com/mgba-emu/mgba](https://github.com/mgba-emu/mgba)  
   - **Purpose**: Runs GBA games on Raspberry Pi.  
   - **License**: MPL-2.0

2. **Qt5** – Cross-platform Application and UI Framework
   - **Repository**: [https://github.com/qt/qt5](https://github.com/qt/qt5)
   - **Purpose**: Provides libraries and tools for building GUI and non-GUI applications across platforms like Linux, Windows, and macOS.
   - **License**: LGPL-3.0 or GPL-2.0 (with commercial licensing available)  

3. **SDL2** – Graphics & Input Handling  
   - **Repository**: [https://github.com/libsdl-org/SDL](https://github.com/libsdl-org/SDL)  
   - **Purpose**: Handles UI rendering and controller input for game selection menu.  
   - **License**: zlib  

4. **ffmpeg** *(Optional)* – Multimedia Framework  
   - **Repository**: [https://github.com/FFmpeg/FFmpeg](https://github.com/FFmpeg/FFmpeg)  
   - **Purpose**: Plays GBA boot animation before emulator startup.  
   - **License**: LGPL-2.1 / GPL-2.0  

5. **wpa_supplicant** – WiFi Management  
   - **Repository**: [https://w1.fi/wpa_supplicant/](https://w1.fi/wpa_supplicant/)  
   - **Purpose**: Allows Raspberry Pi to connect to WiFi networks.  
   - **License**: BSD  

6. **evdev & libinput** – Controller Input Handling  
   - **Repository**: [https://gitlab.freedesktop.org/libinput/libinput](https://gitlab.freedesktop.org/libinput/libinput)  
   - **Purpose**: Ensures 8BitDo Ultimate C controller is detected and usable in UI & emulator.  
   - **License**: MIT

Edit:

Additional open source software packages used include:
### 🎮 Audio & Multimedia

- **ALSA Utilities** – Command-line tools for configuring and testing audio  
  - **License**: GPL-2.0  
  - **Purpose**: Enables sound testing and setup (e.g., `alsamixer`, `aplay`, `speaker-test`)

- **ALSA Library (`alsa-lib`)**  
  - **License**: LGPL-2.1  
  - **Purpose**: Provides audio playback support for Qt5Multimedia and SDL2

### 🎨 Graphics / GUI Stack

- **Mesa3D**  
  - **License**: MIT  
  - **Purpose**: Provides OpenGL and OpenGL ES support for Qt5 and X11 applications on Raspberry Pi  
  - **Drivers used**: `swrast`, `vc4`

- **X.Org X11 Server & Libraries**  
  - **License**: MIT  
  - **Purpose**: Full X11 server stack for Qt5/X11 backend  
  - **Includes**: `libX11`, `libxcb`, `xf86-video-fbturbo`, `xf86-input-evdev`, and more

- **DejaVu Fonts**  
  - **License**: Bitstream Vera / Public domain  
  - **Purpose**: Default font support for Qt5 GUI rendering

### 🎮 Controller & Input

- **eudev**  
  - **License**: LGPL-2.1  
  - **Purpose**: Provides dynamic device management (udev-compatible) to detect plugged-in controllers

- **evtest**  
  - **License**: GPL-2.0  
  - **Purpose**: Used for debugging `evdev` controller input events

### 🧰 Filesystem & Compression

- **e2fsprogs**  
  - **License**: GPL-2.0  
  - **Purpose**: Tools like `resize2fs`, `fsck` for EXT4 root filesystem maintenance

- **minizip / zlib / libzip / zziplib**  
  - **License**: zlib / BSD-like  
  - **Purpose**: File compression/decompression libraries, useful for handling compressed resources or save states

### Firmware

- **Raspberry Pi Firmware (`rpi-firmware`)**  
  - **License**: Various (nonfree blobs + BSD-licensed bootloader tools)  
  - **Purpose**: Enables booting and peripheral support (Bluetooth, Wi-Fi) on RPi 3B+

# Previously Discussed Content
This project builds upon several topics covered in lectures and previous assignments, including:

- **Buildroot Configuration and Customization**  
  - Previously discussed as part of assignments involving embedded Linux build systems.
  - Used here to configure and build a custom **Raspberry Pi 3B+ OS** for running the emulator.

- **Cross-Compilation and Toolchains**  
  - Covered in past coursework, essential for building software like **mGBA** and SDL2 for an embedded system.

- **Device Drivers and Input Handling (evdev & udev)**  
  - Explored in assignments related to embedded hardware interactions.
  - Used in this project to support **8BitDo Ultimate C controller integration**.

- **Networking and Wireless Connectivity**  
  - Discussed in lectures related to **wpa_supplicant and DHCP**.
  - Implemented in this project to enable **WiFi connectivity on Raspberry Pi 3B+**.

- **Filesystem Layout and Boot Processes**  
  - Explored in coursework on embedded Linux bootloader and system startup.
  - Applied here to **auto-launch the UI menu at boot** and streamline the user experience.




# New Content
This project extends beyond previously covered coursework by incorporating new topics:

### **New Topics Previously Discussed in Class but Not in Assignments**
- **Adding Custom Buildroot Packages**
  - Although we discussed Buildroot configurations, this project requires creating a **custom mGBA Buildroot package**.
  
- **Integrating an Emulator in an Embedded Linux Environment**
  - While we learned about cross-compiling applications, we did not specifically cover **porting emulators to embedded systems**.

- **Using SDL2/Qt5 for UI Design and Development**
  - SDL2/Qt5 in relation to UI/graphics programming was **not used in prior assignments for UI development**.
  - This project will aim to develop a basic **full SDL2/Qt5-based menu for ROM selection and emulator launching** and possibly more depending on the complexity.


### **Completely New Topics Not Discussed in Class**
- **Basic Buildroot Configuration for Gaming**  
  - Focus on **removing unnecessary components** to keep the system lightweight.  
  - Explore possible **kernel parameter tweaks** that may improve responsiveness.  
  - Aim to achieve **smooth gameplay performance on Raspberry Pi 3B+** without excessive modifications.

- **Controller Integration for an Embedded System**
  - Covers detecting, mapping, and testing **8BitDo Ultimate C controller input via evdev and SDL2**.

- **Automating a Custom Boot Sequence**
  - Implementing a **pre-launch GBA boot animation** before starting the emulator.

- **Game ROM and Save File Management**
  - Allowing users to **select ROMs, manage save files, and apply cheat codes** from within the UI.

- **Using wpa_supplicant for Dynamic WiFi Setup**
  - Setting up **WiFi connectivity in a Buildroot-based system** for downloading ROMs and save files.

These additions push the project beyond previously discussed coursework, making it a more complete and polished embedded Linux system.

# Shared Material
No components from previous coursework or assignments are directly leveraged in this project.

# Source Code Organization

Buildroot Repository and the application code will be hosted at the [final project code repo](https://github.com/cu-ecen-aeld/final-project-Mosh333).

All project components will be hosted in a **single GitHub repository** for simplicity.

- **Buildroot Configuration, Custom Packages, UI Code, and Scripts** will be maintained in:
  - **GitHub Repository**: [Final Project Repo](https://github.com/cu-ecen-aeld/final-project-Mosh333)

- **No additional repositories are required** since all aspects of the system (Buildroot config, emulator integration, and UI) will be contained in one structured repository.

The repository will include:
- **Buildroot configuration and patches**
- **mGBA integration as a custom Buildroot package**
- **UI source code (SDL2/QT5-based or PyGame)**
- **Custom scripts for launching games, managing saves, and handling input**
- **Startup scripts for auto-launching the menu before starting the emulator**

# Team Members
N/A (This project will be completed individually by Moshiur/Mosh333)

# Schedule Page
See [Schedule](https://github.com/users/Mosh333/projects/1/views/1) and [Schedule Wiki](https://github.com/cu-ecen-aeld/final-project-Mosh333/wiki/Final-Project-Schedule#project-backlog).

## Blockers Identified
At the outset of the project, **no blocking issues** have been identified based on the initial scoping. As implementation progresses, any blockers will be documented and managed accordingly. The project is intentionally structured so that the bulk of the work is completed in the first sprint, with subsequent sprints dedicated to refinement and final adjustments. This approach ensures a smooth development process with a strong risk management strategy.

































