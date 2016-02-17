If you decide to compile AsteroidOS from source be aware that it's a simple process but the first build might take you a lot of time. Report any problem to the [issues tracker](https://github.com/AsteroidOS/asteroid/issues): 

### Building
Start by cloning the main repository using the following command:

    git clone https://github.com/AsteroidOS/asteroid.git
    cd asteroid/

This repository only contains a shell script that populates *src/* with OpenEmbedded and the appropriate layers. Then, it setups the environment for a bitbake build. This command will setup a build for *dory*, the LG G Watch, but you can also build an image for *bass*, the LG G Watch Urbane.

    . ./prepare-build.sh dory    # Be careful that this script must be sourced and not only ran.

Now that the environment is correctly setup, you should be in the build directory. You can now 'bake' your asteroid system. If you want to get debugging symbols and tools use *asteroid-image-dbg*. If you want to develop on the target system use *asteroid-image-dev*.

    bitbake asteroid-image

After a while, the generated image should be available in *build/tmp-glibc/deploy/images/dory/*.

**TODO:** Add the list of packages that should be installed on the host system in order to build an AsteroidOS image.

### Installing
In order to use AsteroidOS, your LG G Watch's bootloader needs to be unlocked. It can be unlocked by rebooting into bootloader mode and unlock it. To reboot your watch to bootloader mode you need to enable developer mode in the android's settings. (If adb doesn't recognize your device use [this guide](http://ktnr74.blogspot.fr/2013/04/universal-udev-rule-for-all-android.html) and unplug replug your watch)

    adb reboot bootloader
    fastboot oem unlock # Accept the notice message

Unlocking the bootloader will perform a factory reset, so you must reboot into Android Wear and reenable developer mode and adb debugging.

You can now try the built image without removing your Android Wear system.

Send the build (which may take several minutes):

    adb push -p build/tmp-glibc/deploy/images/dory/asteroid-image-dory.ext2 /sdcard/linux/rootfs.ext2

Boot the build via fastboot (which you must do each time you want to boot into Asteroid instead of Android Wear):

    adb reboot bootloader
    fastboot boot build/tmp-glibc/deploy/images/dory/zImage-dtb-dory.fastboot

Enjoy! Note that when AsteroidOS is up and running you should be able to run adb shell from your computer to get a remote root shell.