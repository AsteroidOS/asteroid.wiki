Devices Porting
===============
- LG G Watch R
- LG G Watch Urbane
- Motorola Moto 360
- Samsung Gear Live
- Sony Smartwatch 3
- Asus ZenWatch
- Huawei Watch

Core Architecture
=================
- Make BlueZ 5 work
- Retrieve and process info from the activity sensors on devices that have one
- Wake up screen when tilted quickly
- Benchmark and optimize battery life
- Design a watch-phone bluetooth protocol
- Investigate what kind of open-source personal assistant could be used (Sirius, Jasper... ?)
- Shrink android_manifest the same way as Mer did with droid-hal

User Experience
===============
##### WARNING: Always keep in mind that a smartwatch is not a shrinked smartphone and the user often doesn't want to spend more than 5 seconds watching Asteroid
- Design a truly watch-oriented home screen (both suitable for square and round screens)
- Create the following apps:
    - Settings
    - Timer
    - Alarm
    - Compass
    - Agenda

Infrastructure
==============
- Create a Jenkins server for Asteroid daily-builds and packages repositories
- Create a Pootle server for translations

SDK
===
- Port Asteroid to the Android Wear emulator
- Integrate an SDK with Qt Creator
- Write a short guide for new app developers