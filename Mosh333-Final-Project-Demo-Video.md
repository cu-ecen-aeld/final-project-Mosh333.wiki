# Overview

This page provides an overview of Moshiur's (Mosh333) contribution to the AESD Final Project titled **Buildroot Gameboy Advance Emulator Console**.
# Video Outline
See https://drive.google.com/file/d/1D5Rqd_RAQGjuQG3ShQpCaAnRoBiaKwa9/view?usp=sharing

The video demonstrates:
* The console UI
* The features implemented in the project (`Play`, `Download`, `Background` and `Quit`/`Poweroff`)
* How to SSH into the Pi to troubleshoot and do dev work (ssh `root@<ip>` with password of `root`)

## Challenges
My most difficult challenges when implementing this project were:
* Getting `mgba-qt` compiled and running on Raspberry Pi 3B+
* Getting the necessary video and sound drivers configured using `make linux-menuconfig`
* Ad-hoc configuration to make the console experience smooth (many different parts of the stack required adjustments to make everything work)
* Writing the `mgba_menu` UI app in C++
* The develop, test, debug cycle in embedded linux can be very time consuming
* Linux issues require a lot of patience to troubleshoot since more errors and issues are usually silent

## Lessons Learned
The most important lessons I learned from this project were:
* Lesson 1: Linux is hard. Developing on Linux, for Linux is very hard.
* Lesson 2: I gained a much deeper understanding of how Buildroot projects are structured and configured.
* Lesson 3: I learned how to build and configure a custom Linux-based OS for embedded systems using Buildroot.
* Lesson 4: Debugging embedded systems is a full-stack challenge.
* Lesson 5: Embedded UI development taught me valuable skills in Qt and SDL.
* Lesson 6: I learned how to work smarter, not harder. Balance complexity with speed.
* Lesson 7: I learned how to build high-quality solutions on the Raspberry Pi using Buildroot. After completing this course, I feel confident I can build almost any reasonable embedded system.

