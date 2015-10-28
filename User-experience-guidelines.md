A smartwatch is a relatively new type of device that hasn't yet been explored to its full potential. This page aims at highlighting some of the key concepts that are important to make the usage of a smartwatch pleasurable. It also tries to imagine some of the characteristics of the AsteroidOS UI.

### A smartwatch is not a small smartphone
A common misconception about smartwatches is that they are just like a smartphone but with less features and screen-space. It might be frustrating at first but a smartwatch isn't, can't and won't be used like a smartphone. Nobody will ever spend 5 minutes reading an article in the bus on his watch if it can be done more comfortably with a smartphone.

In fact a smartwatch is just as its name suggests, a watch with extra features. We've got to think of the smartwatch usage as a watch usage. Most of the time the user doesn't want to spend more than 5 seconds watching the smartwatch's screen. It's important to always keep in mind that complex interaction is often a bad idea on a smartwatch.

### Less is more
We are not talking about the famous UNIX commands but about the design guideline that should be followed when creating AsteroidOS. Indeed minimalism should always be sought. For example text should be avoided in favor of icons when possible. The screen content should also be limited to one piece of information at a time or it will very quickly become unusable.

### The screen can have different shapes
AsteroidOS and its apps should run on a lot of devices, some will have a square screen (like the LG G Watch) but others will have a rectangular one (like the Samsung Galaxy Gear S), a circular one (like the LG G Watch R) or an almost circular one (like the Moto 360). This means that the design must be adapted to all of those devices at once. Basically, we can't put anything important in the screen corners because they might not be shown.

### The screen is small
Besides the fact that it limits the amount of information that can be shown on screen, a small screen also influences how the user interacts with the device. It's really hard to point at a particular spot of the screen with a finger that is almost as large as the screen. That's why gestures or multi-touch usage can be more convenient on a smartwatch. If push buttons are favored over drag and drop on a PC software, it's the opposite on a smartwatch app.

### Some mockups

/!\ Note: this page is about user experience concepts, those mockups are definitely not how the final design will look like

When designing an app for AsteroidOS, one should first wonder what the content is and what the actions are.
- The content should be shown at the center of the screen in a clear way one piece of information at a time.
- The actions should be accessible in one or more of the four edges of the screen by a simple left/top/right/down swipe. Using the edges ensures that the actions will be shown on squared and circular screen and that they will be as far as can be of each others so that the user can't select the wrong action. Note that it basically limits the number of actions to four which is wanted because we believe that a smartwatch app shouldn't offer plenty of actions. The actions only show an icon which is distinguished of the background by the use of a gradient of different color.

##### Phone-call
<img src="http://pix.toile-libre.org/upload/original/1442495101.png" width="300">
<img src="http://pix.toile-libre.org/upload/original/1442495118.png" width="300">

The most important info is the photo of the caller, it's shown in the background. The actions are represented by the phone icon on top of the shadows whose colors underline the action type.

##### Music player
<img src="http://pix.toile-libre.org/upload/original/1442495122.png" width="300">
<img src="http://pix.toile-libre.org/upload/original/1442495127.png" width="300">

What the user wants to know instantly is what music he is listening to, it's made clear by the cover picture which is shown in the background. He can interact with it through the next, previous and play/pause actions that are available with a swipe.

##### Alarm clock
<img src="http://pix.toile-libre.org/upload/original/1442495132.png" width="300">
<img src="http://pix.toile-libre.org/upload/original/1442495138.png" width="300">

Here the most important info is the hour at which the alarm is ringing, it is shown along an alarm clock to make the event more clear. The user can choose to wake up or go back to sleep by swiping the sun or the moon.