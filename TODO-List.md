AsteroidOS is a large project and involves many activities. Here is a list of some of the things that should be done in the future. If you want to get started with one of those task get in touch with us via IRC on #asteroid@irc.freenode.net and take a look at the "Building AsteroidOS" and "Creating an AsteroidOS App" pages of this wiki.

### Core Architecture
- Retrieve and process info from the activity sensors on devices that have one
- Wake up screen when tilted quickly (MCE)
- Benchmark and optimize battery life
- Design a watch-phone bluetooth protocol
- Shrink android_manifest the same way as Mer did with droid-hal

### Applications
- Compass
- Phone app
- Agenda (sync to Sunrise/iCal/Google Calendar/Outlook Calendar)
- Music player (via bluetooth/music files in SD card)
- Memo notes (text and voice, synced from phone)
- Maps (offline with [maps.me](https://en.wikipedia.org/wiki/MAPS.ME) / online using bluetooth to phone with [OpenStreetMap](https://www.openstreetmap.org/) ?)
- Health tracker
- Weather ( [openWeatherMap](http://openweathermap.org/) ?)
- Personal assistant (via [Sirius](http://sirius.clarity-lab.org/) ?)

Most of these applications will be completed when Asteroid OS gains Bluetooth sync with the phone (using open source Android app [Asteroid OS Sync](https://github.com/AsteroidOS/AsteroidOSSync)) as they need data from a smartphone (phone, music, maps, weather...)

You can learn more about creating Qt apps for Asteroid OS here: https://github.com/AsteroidOS/asteroid/wiki/Creating-an-Asteroid-App

### Online Infrastructure
- Create a Jenkins server for AsteroidOS daily-builds and packages repositories
- Create a Pootle server for translations

### SDK
- Port AsteroidOS to the Android Wear emulator
- Package an SDK with Qt Creator