---
title: "Quality control app for OptiTrack motion capture systems"
summary: "A quality control application designed for OptiTrack motion capture systems. The app analyzes images to identify and grade relevant lens features, such as the circularity of markers and specific image characteristics. It also automates the lens focusing process, ensuring optimal performance and accuracy in motion capture setups."
platform: "Desktop"
source: "https://github.com/OptiTrack/Production-Lens-Validation"
stack: "Qt, OpenCV, C++, OptiTrack SDK"
date: "2026-02-24"
status: "Finished in 2026"
cover: "/projects/camera.webp"
gallery: ["/projects/camera2.webp", "/projects/camera3.webp"]
---

### The problem
OptiTrack makes motion capture systems, and their lenses need to be checked for quality. Previously, this was done manually, which was time-consuming and very vibe based.

### What we built
My team built a desktop app to make those checks more reliable and efficient:

- **Lens grading:** analyzes images to grade lens features, such as the circularity of markers
- **Automatic focusing:** focuses the lens without someone doing it by hand

The app is written in C++, with Qt for the interface, OpenCV for image processing, and the OptiTrack SDK to connect with their motion capture systems.

### My part
I built the Simplified Chinese translation using Qt's translation system, set up so new languages can be added in one place. I also built the general settings tab that ties into it.

### How it turned out
The project is finished, and my team handed it off to OptiTrack's engineers. It was a great experience to work on something with a real-world application.
