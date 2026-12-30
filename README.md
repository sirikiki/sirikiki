# Sirui Yang

**Intelligent Perception Engineering · Computer Vision · Embedded Systems**

I study Intelligent Perception Engineering and build tools for measuring motion with cameras. I’m interested in how to tell when a measurement is trustworthy, especially when a marker disappears or a small error in position changes the physical result.

| [Stereo Motion Measurement](https://github.com/sirikiki/Stereo-Motion-Measurement) | [Trifilar Lab](https://github.com/sirikiki/TrifilarLab) |
| :---: | :---: |
| [![Stereo views and a reconstructed 3D trajectory](https://github.com/sirikiki/Stereo-Motion-Measurement/blob/main/docs/images/monitor.png?raw=true)](https://github.com/sirikiki/Stereo-Motion-Measurement) | [![Pendulum twist angle with selected peaks and troughs](https://github.com/sirikiki/TrifilarLab/blob/main/README-assets/selected-cycles.png?raw=true)](https://github.com/sirikiki/TrifilarLab#experimental-results) |
| 3D position from a stereo camera | Moment of inertia from a pendulum’s motion |

## [Stereo Motion Measurement](https://github.com/sirikiki/Stereo-Motion-Measurement)

I built this desktop application to track a single circular marker in 3D. It rectifies the two camera views, detects the marker in each and triangulates its position. A frame that fails the geometry checks leaves a gap in the trajectory. The recording preserves the reason for rejection alongside the raw and filtered measurements.

To check a setup, I use a **move-and-return test**. Moving the marker a known distance tests displacement accuracy. Returning it to the starting point tests repeatability.

[Marker detection](https://github.com/sirikiki/Stereo-Motion-Measurement/blob/main/source/marker_tracking.py) · [Triangulation](https://github.com/sirikiki/Stereo-Motion-Measurement/blob/main/source/stereo_reconstruction.py) · [Validation procedure](https://github.com/sirikiki/Stereo-Motion-Measurement#accuracy-validation-a1--b--a2)

## [Trifilar Lab](https://github.com/sirikiki/TrifilarLab)

I led our experimental team and worked on the software, camera setup and repeated trials. Three ArUco markers let us track the disk’s twist angle, select complete oscillations and estimate the period. We compared the resulting moments of inertia with photogate measurements across three loading conditions.

**What the error revealed.** With eight steel balls on the disk, the vision estimate differed from the theoretical inertia by **1.255%** for the whole system. For the balls alone, the difference was **10.847%**. Subtracting the empty disk’s inertia left a much smaller quantity, so the errors in the two measurements had a larger relative effect.

[Experimental results](https://github.com/sirikiki/TrifilarLab#experimental-results) · [Measurement method](https://github.com/sirikiki/TrifilarLab#how-it-works) · [Source code](https://github.com/sirikiki/TrifilarLab/tree/main/source)

## Embedded systems

I also work with C and the Raspberry Pi Pico SDK. On the RP2040, I designed a two-slot flash storage scheme to recover configuration data after a power loss during a write.
