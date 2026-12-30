# Howdy, partner! 👋

I’m Sirui Yang, an Intelligent Perception Engineering student. I spend a lot of time trying to get cameras, circuits and bits of code to agree on what just happened.

One of my favorite questions is **“How do we know that number is right?”** Sometimes the answer takes a little Python. Sometimes it takes a shorter ground lead on the oscilloscope.

## A little about me

I like moving back and forth between the screen and the workbench. I might spend the morning writing a tracker and the afternoon figuring out why a perfectly good tracker keeps losing sight of a shiny piece of metal.

Working with industrial cameras taught me to pay attention to the light before I touch the code. For one inspection task, I tried low-angle lighting and a polarizing filter to bring out marks on a reflective surface. I wrote a guide for new engineers on the team. Trying to explain a camera setting to someone using the software for the first time is a pretty good way to find out how well I understand it myself.

## Two projects you can explore

| [Stereo Motion Measurement](https://github.com/sirikiki/Stereo-Motion-Measurement) | [Trifilar Lab](https://github.com/sirikiki/TrifilarLab) |
| :---: | :---: |
| [![Stereo views and a reconstructed 3D trajectory](https://github.com/sirikiki/Stereo-Motion-Measurement/blob/main/docs/images/monitor.png?raw=true)](https://github.com/sirikiki/Stereo-Motion-Measurement) | [![Pendulum twist angle with selected peaks and troughs](https://github.com/sirikiki/TrifilarLab/blob/main/README-assets/selected-cycles.png?raw=true)](https://github.com/sirikiki/TrifilarLab#experimental-results) |
| 3D position from a stereo camera | Moment of inertia from a pendulum’s motion |

### [Stereo Motion Measurement](https://github.com/sirikiki/Stereo-Motion-Measurement)

This one started with a question about VR. Could I move something around in front of a pair of cameras and watch its path take shape in 3D?

I built a Windows app around a simple target, a black circle on a light background. It finds the center in both views and uses the calibrated camera geometry to work out where the marker is in space. You can watch the trajectory live, save a run and play it back.

My favorite part is what happens when the tracker loses the marker. The plot leaves a gap, and the recording tells you why the frame was rejected. You can also switch between the raw positions and the smoothed path to see what the filter changed.

[Marker detection](https://github.com/sirikiki/Stereo-Motion-Measurement/blob/main/source/marker_tracking.py) · [Triangulation](https://github.com/sirikiki/Stereo-Motion-Measurement/blob/main/source/stereo_reconstruction.py) · [Validation procedure](https://github.com/sirikiki/Stereo-Motion-Measurement#accuracy-validation-a1--b--a2)

### [Trifilar Lab](https://github.com/sirikiki/TrifilarLab)

In a physics lab, two readings of a pendulum's period can differ by a few milliseconds. I wanted to rewind the experiment and see what the disk was doing when that happened. Did it swing sideways when we let go? Did the camera move?

I led our team and worked on the software, camera setup and repeated trials. We put three ArUco markers on the disk and used their motion to plot the twist angle over time. With the peaks and troughs visible, we could check which cycles went into the period estimate and compare the resulting moment of inertia with our photogate measurements.

One result caught me by surprise. With eight steel balls on the disk, our vision estimate was **1.255%** off the theoretical value for the whole system. For the balls alone, it was **10.847%** off. The balls contributed only about an eighth of the empty disk's inertia. Once we subtracted the disk's contribution, a small difference in the measurements mattered a lot more.

[Experimental results](https://github.com/sirikiki/TrifilarLab#experimental-results) · [Measurement method](https://github.com/sirikiki/TrifilarLab#how-it-works) · [Source code](https://github.com/sirikiki/TrifilarLab/tree/main/source)

## Away from the camera

**One of my favorite test rigs has a very simple job.** A Raspberry Pi Pico cuts power to another board. I wanted to know what would happen if an RP2040 lost power halfway through saving its settings. I wrote a two-slot storage scheme in C, then used the second board to interrupt the first during erase, write and commit. In all 20 tests where I cut power during erase, the two-slot version recovered the previous settings.

**The case of the mysterious capacitor.** I was measuring how much a supply voltage dipped when I switched on a load. One capacitor gave me a result I couldn’t reproduce. The culprit was a lead sitting in an unconnected breadboard hole. I checked the connections and ran the comparison again. These days, I like to start with a quick check of the setup before I go looking for a more interesting explanation.

## What I reach for

- **Python, NumPy and OpenCV** for working with images, plotting signals and checking an idea against recorded data.
- **PySide6** when I want someone else to be able to run an experiment without opening a terminal.
- **C and the Pico SDK** for work on the RP2040. I've also worked with the ESP32-C3 and PlatformIO.
- **SOLIDWORKS and a 3D printer** when the problem is getting a part to stay exactly where it belongs. One example was a fixture that let an optical grating move with a wire as it stretched.

## A question I'm still thinking about

I'm curious about what happens when a camera and an inertial sensor disagree about how something moved. How much of that disagreement comes from the sensors, and how much comes from when each one took its reading?

If you've built a tracker or found a clever way to test one, I'd love to hear how you did it.
