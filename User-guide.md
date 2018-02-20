This page introduces you to all of the functionality of the Bell-Boy by taking you through a typical training session.

Note that the functionality of the Bell-Boy is under rapid further development and as these pages are updated with the new functionality, things may become more out of step with the version of the software that you originally installed.  The software on your device can, however, be updated (see later).

# Contents
* [Attaching the device to a bell](#attaching-the-device-to-a-bell)
* [Connecting your computer](#connecting-your-computer)
* [A calibration session](#a-calibration-session)
* [Recording a session](#recording-a-session)
* [Comparing strokes](#comparing-strokes)
* [Settings](#settings)
* [Downloading saved sessions](#downloading-saved-sessions)
* [Shutdown](#shutdown)
* [Power and battery](#power-and-battery)
* [Updating the software on your Bell-Boy](#updating-the-software-on-your-bell-boy)


## Attaching the device to a bell
(Safety first - all bells must be down before entering the bell chamber.)
Presently the Bell-Boy is designed to be mounted on the top of the headstock.  It can be mounted power button left or power button right (the software detects which orientation it is in and adjusts automatically).  See the two ticked pictures below.  Do not mount the Bell-Boy at an angle (the picture with the cross) but don't worry about getting the Bell-Boy sides exactly parallel with the sides of the headstock, just accurate by sight or by touch will be sufficient).

I am aware that some headstocks have curved tops which won't suit the preferred mounting position.  There are, therefore, two planned alternative mounting positions, one on the side of the headstock and one on the bell wheel.  I have not yet written the code to enable the alternative mounting positions...

![Where to mount the Bell-Boy](https://github.com/BBUK/Bell-Boy/blob/master/images/Mounting.png)

The Bell-Boy is secured by duct tape as illustrated below.  It just needs one or two thickness of tape all the way round.  Once taped onto the headstock, power on the device (press the button on the front for 5-6 seconds until the LED lights) and you can then leave the bell chamber.

![Stuck on the headstock](https://github.com/BBUK/Bell-Boy/blob/master/images/BBtaped.png)

## Connecting your computer
Back in the ringing chamber, start up your computer or tablet.  Go to the wifi settings and connect to the Bell-Boy wifi network.  Accept any security warnings (the network does not have a passphrase associated with it so is completely open).

Once connected to the network, open a browser window and in the address bar type 10.0.0.1 (or http:10.0.0.1) and the home page should appear after a few seconds.  Here is what it should look like and details of the various areas of the screen and the various controls.

[insert image]

Notes:

(1) Wifi has a limited range.  The Bell-Boy seems to work fine when separated from the bell chamber by about five metres or so.  I have not tried anything more than this.  Towers can, however, have much greater distances between ringer and bell so I would like some feedback as to range experienced by users.  If necessary, I can easily provide code and instructions to build a portable wifi repeater with a very sensitive receiver that can be mounted closer to the bell (the spider seems to be a good place for this...)

(2) You will need a computer/tablet with a browser that is newer than (about) 2012 (it does not matter how old the computer or tablet is as long as it has or has been updated to broswer version released after this date).  The crucial elements are that the browser should support Javascript and websockets.   All mainstream browsers will do so but I know that there are some modern speciality browsers that won't.  The software running on the Bell-Boy device has been extensively tested on Chrome, Chromium, Firefox, Edge and the last version of Internet Explorer. If the page does not appear in full, it is possible that your computer may have Javascript disabled (quite common on some work tablets and many mobile phones).  See if you can try to enable Javascript on your device's settings menu

## A calibration session
Once your browser has connected to the Bell-Boy device, it is time to start a calibration session.  This calibration does two things.  The first is to work out how gravity pulls the bell round (so that this effect can be subtracted from the readings presented on the screen).  The second is to use a known point of the bell's motion to calculate a correction value (I call it a nudge) to take account of any slight (less than 5 degrees or so) inaccuracies in the mounting of the device or the bell.

First ring up the bell to which the Bell-Boy is attached.  The Bell-Boy assumes that all recordings start with the bell at stand at handstroke.  It will get terribly confused if you ring the bell up with a recording running or if you start a recording at stand at backstroke.  It won't break anything, you just won't get good results.

To calibrate, get the ringer (or yourself) ready and push the record control - there is no need to enter a file name, just click "Start recording".  If the screen counts up the number of samples received (see the status line) then ring about 10 or so full strokes.  Once you have done these, press the stop control on the browser screen.

There is no need for the calibration strokes to be particularly smooth or accurate and there is no need to rush in starting the calibration session or in stopping the recording once you have finished it.  Take your time.

Then press the settings control and, in the pop up that appears, press the calibrate button and that's it.  The system is now calibrated and is ready to use.

You will note that when you clicked the calibration button, the text of the button changes to have a number appear.  That is just a calibration value and you don't need to know it or use it at all.

Notes:

(1) The software uses something called an Extended Kalman Filter to work out what angle the bell is at any particular time.  The chosen filter is really good but the nature of these things is such that the filter can only provide a best guess.  The bell system is, however, really simple (much simpler than a spaceship, aeroplane or a drone) and there are actually six "known points" in each stroke and (in theory) any of these can be used to provide a fix as to the angle at which the bell is really at.  The Bell-Boy presently only uses two.  When the bell moves from rotational acceleration to deceleration at the hand- or back- halves of the stroke the bell should be with its open end facing directly towards the ground and the software applies a fix at that point.  The other four fix points are with the open end of the bell exactly parallel with the ground which is where the bell's acceleration or deceleration is greatest.  Two of these points are difficult to use for fixing purposes as they appear just after the clapper hits and there is a load of accelerative noise.  The remaining two fix points could be used BUT would require a decent (and fast) peak finding algorithm. [move to technical section]

(2) Most of the bells we have tried the device on report a calibration value of within 3-4% of 886.  This may well be a constant(ish) number across all bells.  It represents (in degrees per second squared) the acceleration and deceleration of the bell when its open end is parallel with the ground and is used to null out the effect of gravity on the bell. [move to technical section]

## Recording a session


## Comparing strokes


## Settings


## Downloading saved sessions


## Shutdown
You can shutdown the Bell-Boy in two ways.  The first is by holding the power button on the front of the device down for five or six seconds (and the device should then shutdown within the next 30 seconds).  The second is to select the power control in the web interface and then press OK in the resulting pop-up.

You should not power down the Bell-Boy by removing its batteries unless the other methods of powering down have not worked.  The software running on the Bell-Boy needs to be cleanly shut down and whilst removing the batteries might appear to be OK nine times out of ten, there is a possibility of corrupting the software on the devices SD card (resulting in a failure to start up and requiring a re image of the SD card or a replacement SD card).

## Power and battery
Your Bell-Boy should only be powered with NiMH (nickel metal hydride) or NiCad (nickel cadmium) rechargeable batteries.  The higher voltage presented by non-rechargeable batteries could overstress or break certain components in the Bell-Boy.

The batteries should last at least 5 hours.  If the battery power gets too low, then the Bell-Boy will automatically power down.  If you have the web interface open then you will see "Low battery warning" appearing in the status bar, this is a five minute warning of an impending automatic shutdown.  

Note:
(1) It is possible to redesign the circuitry of the Bell-Boy to be more tolerant of non-rechargeable (1.5V) batteries, it is simply a case of adding a zener clamp to the part of the circuit that detects whether the power button is pressed. 

## Updating the software on your Bell-Boy