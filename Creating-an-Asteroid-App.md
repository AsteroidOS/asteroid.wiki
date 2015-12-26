For now, the app creation process for AsteroidOS needs some efforts in order to generate and install the Software Development Kit. However, the SDK installation should be made easier in the future.

### Install the Cross Compilation Toolchain
If you've already got an OpenEmbedded build directory via the 'Building AsteroidOS' page, cd to that directory. Else, create one with:

    git clone https://github.com/AsteroidOS/asteroid
    cd asteroid/

Then, build the cross compilation toolchain with:

    . ./prepare-build.sh dory
    bitbake meta-toolchain-qt5

This will generate an installation script in *tmp-glibc/deploy/sdk/*, you can run it as follow:

    tmp-glibc/deploy/sdk/oecore-x86_64-armv7a-vfp-neon-toolchain-nodistro.0.sh

This script will install the cross compiler and ARM libraries in */usr/local/oecore-x86_64* by default, along with a script that needs to be sourced before every build. If you want to build a simple project via the terminal, this can be done like that:

    source /usr/local/oecore-x86_64/environment-setup-armv7a-vfp-neon-oe-linux-gnueabi
    qmake
    make

### Configure QtCreator for cross compilation
Before running QtCreator you must run the previously mentioned script:

    source /usr/local/oecore-x86_64/environment-setup-armv7a-vfp-neon-oe-linux-gnueabi
    qtcreator

This can be done automatically by prepending "source /usr/local/oecore-x86_64/environment-setup-armv7a-vfp-neon-oe-linux-gnueabi" before #!/bin/sh in */usr/bin/qtcreator.sh*

Now that you are in QtCreator go to '*Tools->Options->Build & Run*' and 
* In the Compilers tab add the following g++: */usr/local/oecore-x86_64/sysroots/x86_64-oesdk-linux/usr/bin/arm-oe-linux-gnueabi/arm-oe-linux-gnueabi-g++*
* In the Qt Versions tab add the following qmake: */usr/local/oecore-x86_64/sysroots/x86_64-oesdk-linux/usr/bin/qt5/qmake*
* In the Kits tab add a kit with the previously chosen Qt5 version and compiler, set the sysroot to */usr/local/oecore-x86_64/sysroots/armv7a-vfp-neon-oe-linux-gnueabi/* and let the other variables empty.

**TODO:** Setup '*Tools->Options->Devices*' for automatic app installation (needs SSH: over PPP over adb ??)

### First app
Asteroid-Calendar can act as a cool QML demo app available to make the first step into AsteroidOS development easier. You can clone it, build it, install it and then modify it to follow  your needs:

    git clone https://github.com/AsteroidOS/asteroid-calendar
    cd asteroid-calendar/
    source /usr/local/oecore-x86_64/environment-setup-armv7a-vfp-neon-oe-linux-gnueabi
    qmake
    make
    adb push asteroid-calendar /usr/bin/
    adb push asteroid-calendar.desktop /usr/share/applications/

If it wasn't already installed, a new icon should have already appeared on asteroid-launcher, try to run it and you should get a QtQuick Controls Calendar component.

You can start by modifying occurrences of "asteroid-calendar" to your app's name. Then you can change the *.desktop file which describes the icon on the apps launcher. Then modify main.qml to describe your UI. To get started with QML development you can read the [official tutorial](http://doc.qt.io/qt-5/qml-tutorial.html).

### Tips and tricks
If you want to start your app from the command line open a shell with adb shell and then run

    XDG_RUNTIME_DIR=/run/user/1000/ asteroid-calendar --platform wayland-egl

If you want to disable screen locking for easier development you can enable the demo mode of mce with:

    mcetool -D on