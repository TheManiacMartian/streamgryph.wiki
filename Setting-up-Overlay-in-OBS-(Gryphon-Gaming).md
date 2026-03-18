**By: Aryan (Martian)**

This guide will run through setting up StreamGryph for Gryphon Gaming streams, including the overlay. I tried setting this up to be as easy as possible so hopefully it isn't too hard to follow.

**In the end it should looks something like:**

<img alt="team select screen" src="https://i.gyazo.com/f67be4ff34abb022aeed4ec11a7816af.jpg" width="500px">
<img alt="starting soon screen" src="https://i.gyazo.com/ec58be687e441bfe686dae5ae6768ecb.jpg" width="500px">
<img alt="in game screen" src="https://i.gyazo.com/201fc0dbdb65eeb310ba1a8cb4712b42.jpg" width="500px">

_This design is subject to change with newer versions._

## Downloading the Overlay
The first step in this process is to download the Overlay assets for the Gryphon Gaming stream, to get the latest version, we are going to download directly from the repository [here](https://github.com/TheManiacMartian/streamgryph_ggoverlay).

There are a few ways to download this to your computer, but if you are not looking to edit the repo you can easily download it by going to `Code->Download ZIP` at the top of the page:

<img alt="download zip" src="https://i.gyazo.com/6f3751289237d732a0f3cb08c9b436de.png" width="500px">

From there you can extract the zip into a safe folder to contain the assets for streams.

## Font Installation
THE FONT FOR THE STREAM NEEDS TO BE INSTALLED FROM [HERE](https://www.dafont.com/moderniz.font).

After downloading it please install it to your computer by opening it and clicking on install font.

After it is installed restart OBS and set the font for all text scenes (if it didn't already set itself).

## Importing into OBS
From here we can import the Scene Collection into OBS. To do this open OBS, and at the top of the screen go to `Scene Collection->Import`

<img alt="download zip" src="https://i.gyazo.com/3bde3390a1316924d327ad27eafd1b7f.png" width="500px">

Now just select the matching `Gryphon_Gaming_Esports.json` file inside of the overlay folder to import into OBS.
(Ex. for Marvel Rivals, select `Gryphon_Gaming_Esports__Marvel_Rivals.json`)

### Missing Files
<img alt="download zip" src="https://i.gyazo.com/6ff1dd27dca680b2b1ee703b9cf5406e.png" width="500px">

**If there are missing files** (like above), you want to select the `Search Directory...` button for these folders:

* Root folder (streamgryph_ggoverlay)
* sounds folder
* images/bg folder
* video folder

These should fill out any missing files.

## Setting up StreamGryph

Now we just need to setup StreamGryph, this part is fairly easy.

First you want to download the latest release of StreamGryph from the [Releases page](https://github.com/TheManiacMartian/streamgryph/releases). 

Note that if you are running on mac, you will need to run the exe through [Wine](https://www.winehq.org/)

From here you simply drag the executable file into the overlay folder, it should fit in like this:

<img alt="download zip" src="https://i.gyazo.com/7be824add40ece3fe6d6b2780d568eb4.png" width="500px">

If the file gets flagged for being a virus, make sure to let it through the antivirus as an exception.

From here it should work! Let me know in the server (@themaniacmartian) if you need any help.
