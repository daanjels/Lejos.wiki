## Install the LejosEV3 software package on your computer
* MacOs or Linux

Download the latest tar of Lejos form SourceForge.
I used this download link:
https://sourceforge.net/projects/ev3.lejos.p/files/0.9.1-beta/

* Windows if you're brave at heart

Download the installer or the zip form the download link
It is important to remember where you put the leJOS software. I stored it in the utilities under MacOS. You need to set that path in your Eclipse environment

## Install the LejosEV3 plugin for Eclipse
Simply go to Eclipse Market, look for Lejos and select the correct plugin. Eclipse will install it for you.
Once that is done you need to set the path to your leJOS software package. You can check to see if everything is setup correctly by starting the EV3 command tool. If the path is set, it will start up fine.

## Install leJOS on your EV3 brick
You need an SD card to install the leJOS package on your EV3 brick. Make sure it is 1GB minimum and 32GB maximum. And follow these steps:

1. format the card as FAT32
2. write the sd500.img onto the disk (the sd500.img comes with the leJOS package)
3. unzip lejosimage.zip into the root of the SD card
4. copy the JRE from Oracle ejre-7u60-fcs-b19-linux-arm-sflt-headless-07_may_2014.tar in the same directory (http://java.com/legomindstorms)
5. make sure the JRE ends with .tar otherwise it won't work, and don't extract it, the installer will extract it onto the brick.

You're all set!