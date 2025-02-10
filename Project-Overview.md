

TBD: Fill in all sections below, Writing "N/A" if a section is not applicable to your project.

# Buildroot Advance Emulator Console

# Overview

TBD: Add your project overview, including goals and motivation. Include at least one block diagram showing all hardware components and interactions.

* The goal of this project is to develop a full [Game Boy Advance](https://en.wikipedia.org/wiki/Game_Boy_Advance) console gaming experience on the Raspberry Pi 3B+ platform
* The display will be a 21.5 inch, 1080p HDMI monitor with a built-in speaker
* The controller will be a [8BitDo Ultimate C 2.4G Wireless Controller](https://www.8bitdo.com/ultimate-c-2.4g-wireless-controller/), which is compatible with Windows, Android, and Raspberry Pi
* A standard keyboard and mouse will be used to navigate and configure the system

<hr>

This project will be completed individually.

### Project Diagram
![ecea_5307_project_diagram drawio](https://github.com/user-attachments/assets/f8c93a7d-e04d-49b7-830c-b5e587af7dd0)



# Target Build System
Buildroot

# Hardware Platform
TBD: Mention hardware platform you plan to use. Include additional detail about how you plan to support with your build platform, including links to relevant documentation, if not in the list of currently [Supported Hardware](https://github.com/cu-ecen-aeld/aesd-assignments/wiki/Supported-Hardware-Platforms).

TBD: Mention the number and type of boards you would like to borrow from the department for your project or if you plan to source the hardware yourself.

This project will utilize a Raspberry Pi 3 B+ since it was available on hand and due to its compatibility with Buildroot and since it has Wifi built-in. It will interface with an 8BitDo Ultimate C 2.4G Wireless Controller and the Raspberry Pi will be hooked up to a 1080p monitor with built-in speaker via HDMI.


# Open Source Projects Used

This project will utilize the following open-source projects beyond the base Buildroot packages:

1. **mGBA** – Game Boy Advance Emulator  
   - **Repository**: [https://github.com/mgba-emu/mgba](https://github.com/mgba-emu/mgba)  
   - **Purpose**: Runs GBA games on Raspberry Pi.  
   - **License**: MPL-2.0  

2. **SDL2** – Graphics & Input Handling  
   - **Repository**: [https://github.com/libsdl-org/SDL](https://github.com/libsdl-org/SDL)  
   - **Purpose**: Handles UI rendering and controller input for game selection menu.  
   - **License**: zlib  

3. **ffmpeg** *(Optional)* – Multimedia Framework  
   - **Repository**: [https://github.com/FFmpeg/FFmpeg](https://github.com/FFmpeg/FFmpeg)  
   - **Purpose**: Plays GBA boot animation before emulator startup.  
   - **License**: LGPL-2.1 / GPL-2.0  

4. **wpa_supplicant** – WiFi Management  
   - **Repository**: [https://w1.fi/wpa_supplicant/](https://w1.fi/wpa_supplicant/)  
   - **Purpose**: Allows Raspberry Pi to connect to WiFi networks.  
   - **License**: BSD  

5. **evdev & libinput** – Controller Input Handling  
   - **Repository**: [https://gitlab.freedesktop.org/libinput/libinput](https://gitlab.freedesktop.org/libinput/libinput)  
   - **Purpose**: Ensures 8BitDo Ultimate C controller is detected and usable in UI & emulator.  
   - **License**: MIT

# Previously Discussed Content
TBD: Mention any content covered in previous assignments, lectures, or book sections you plan to use with the project as a basis. For instance, if you plan to use the aesdsocket or aesdchar componets either partially or completely.

# New Content
TBD: Mention the new content you plan to cover with your assignment, separating between items we've discussed in class already but not included in previous assignments and items we have not yet discussed in class.

# Shared Material
TBD: Detail any portion of the project leveraged from other coursework or using [components from previous semesters](https://github.com/cu-ecen-5013/buildroot-assignments-base/wiki) by yourself or others.

# Source Code Organization
TBD: Modify the content below:

Buildroot Repository will be hosted at the [final project code repo](https://github.com/cu-ecen-aeld/final-project-Mosh333).

Application code will also be hosted in the [final project code repo](https://github.com/cu-ecen-aeld/final-project-Mosh333)

All project components will be hosted in a **single GitHub repository** for simplicity.

- **Buildroot Configuration, Custom Packages, UI Code, and Scripts** will be maintained in:
  - **GitHub Repository**: [Insert Your Repo Link Here]

- **No additional repositories are required** since all aspects of the system (Buildroot config, emulator integration, and UI) will be contained in one structured repository.

The repository will include:
- **Buildroot configuration and patches**
- **mGBA integration as a custom Buildroot package**
- **UI source code (SDL2-based or PyGame)**
- **Custom scripts for launching games, managing saves, and handling input**
- **Startup scripts for auto-launching the menu before starting the emulator**


# Schedule Page
See [Schedule](https://github.com/cu-ecen-aeld/final-project-Mosh333/wiki/Final-Project-Assignment-Schedule)








































