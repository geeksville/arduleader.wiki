This document is intended to be a collaborative set of instructions/design decisions for developers interested in extending or reusing the Andropilot code.  

# Useful fundamentals

# Design overview

## Build structure
Andropilot is actually part of a larger framework for a JVM based ground controller.  The top level project actually builds a number of different sub targets:

* Andropilot - the top level Android application - allowed to use Android.  Please try to put only android specific code in this project.  If you are adding a feature useful to other platforms, please put it into common instead.
* Posixpilot - A command line 'desktop' GCS, currently it is mostly used as a test harness to run code that will eventually be in Andropilot.  However, it wouldn't be too hard to add a basic GUI to this application or to run it as a headless daemon.  This project is allowed to assume it is running on a Posixish architecture.
* Common - Common mavlink and flight code used by any target.  Please use only standard java or scala code and no platform specific native libraries.
* Scandroid - A library of utility classes to make Scala development on Android more idiomatic.  Until you get into things deeper you probably just want to use this library 'as-is'.

# Development workflow
This section gives additional guidance on how to build and debug this software (see README.md in the project for setup instructions).

## Test first on desktop
The compile-link-debug cycle for Android is a little slow.  So I try to do as much debugging and development in Posixpilot as possible.  The usual workflow is to add a new feature in the common tree, then build and test it in posixpilot.  This works well because the Eclipse IDE (with the Scala-IDE plugin) gives a very nice debugger environment.

## Then test on android
Currently I do all my executable android builds in SBT alone (using eclipse only to debug syntax errors and get code completion as I edit).  Use 'project andropilot' in sbt to select the android project.

If you are using the USB link on your tablet for the 3dr radio, you'll probably want to install an 'adb wifi' app from the market then use 'android:start-emulator' to install onto the device.  

If you are directly connecting your tablet to the desktop via USB you should run 'android:start-device'.

One note on performance: SSDs (or ramdisk) makes a huge difference in the proguard portion of the build.  This step is run implicitly when you build an android package.  With a SSD this step takes about two seconds, without it is closer to a minute.

# Case studies

## Adding a HTTP server
