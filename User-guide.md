This page introduces you to all of the functionality of the Bell-Boy by taking you through a typical training session.

Note that the functionality of the Bell-Boy is under rapid further development and as these pages are updated with the new functionality, things may become more out of step with the version of the software that you originally installed.  The software on your device can, however, be updated (see later).

# Contents
* [Attaching the device to a bell](#attaching-the-device-to-a-bell)
* [Connecting your computer](#connecting-your-computer)
* [A calibration session](#a-calibration-session)
* [Recording a session](#recording-a-session)
* [Downloading saved sessions](#downloading-saved-sessions)
* [Playback a session](#playback-a-session)
* [Skipping through a session](#skipping-through-a-session)
* [Comparing strokes](#comparing-strokes)
* [Settings](#settings)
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

![Main Screen Guide](https://github.com/BBUK/Bell-Boy/blob/master/images/MainScreenGuide.png)

Notes:

(1) Wifi has limited range.  The Bell-Boy seems to work fine when separated from the bell chamber by about five metres or so.  I have not tried anything more than this.  Towers can, however, have much greater distances between ringer and bell so I would like some feedback as to range experienced by users.  If necessary, I can easily provide code and instructions to build a portable wifi repeater with a very sensitive receiver that can be mounted closer to the bell (the spider seems to be a good place for this...)

(2) You will need a computer/tablet with a browser that is newer than (about) 2012 (it does not matter how old the computer or tablet is as long as it has or has been updated to broswer version released after this date).  The crucial elements are that the browser should support Javascript and websockets.   All mainstream browsers will do so but I know that there are some modern speciality browsers that won't.  The software running on the Bell-Boy device has been extensively tested on Chrome, Chromium, Firefox, Edge and the last version of Internet Explorer. If the page does not appear in full, it is possible that your computer may have Javascript disabled (quite common on some work tablets and many mobile phones).  See if you can try to enable Javascript on your device's settings menu

## A calibration session
Once your browser has connected to the Bell-Boy device, it is time to start a calibration session.  This calibration does two things.  The first is to work out how gravity pulls the bell round (so that this effect can be subtracted from the readings presented on the screen).  The second is to use a known point of the bell's motion to calculate a correction value (I call it a nudge) to take account of any slight (less than 5 degrees or so) inaccuracies in the mounting of the device or the bell.

First ring up the bell to which the Bell-Boy is attached.  The Bell-Boy assumes that all recordings start with the bell at stand at handstroke.  It will get terribly confused if you ring the bell up with a recording running or if you start a recording at stand at backstroke.  It won't break anything, you just won't get good results.

To calibrate, get the ringer (or yourself) ready and push the record control - there is no need to enter a file name, just click "Start recording".  If the screen counts up the number of samples received (see the status line) then ring about 10 or so full strokes.  Once you have done these, press the stop control on the browser screen.

There is no need for the calibration strokes to be particularly smooth or accurate and there is no need to rush in starting the calibration session or in stopping the recording once you have finished it.  Take your time.

Once you have stopped recording the calibration session, press the settings control and, in the pop up that appears, press the calibrate button and that's it.  The system is now calibrated and is ready to use.

You will note that when you clicked the calibration button, the text of the button changes to have a number appear.  That is just a calibration value and you don't need to know it or use it at all.

Note:
Most of the bells we have tried the device on report a calibration value of within 3-4% of 886.  This may well be a constant(ish) number across all bells.  It represents (in degrees per second squared) the acceleration and deceleration of the bell when its open end is parallel with the ground and is used to null out the effect of gravity on the bell.  I would like to see what numbers are reported by others as if this is really a constant then I can remove this calibration step.

## Recording a session
The calibration value you have calculated will be retained for all future ringing sessions until the device is switched off or until the browser window is refreshed (refreshing the browser window works like a soft reset).  If you switch off the device or refresh the browser window and don't want to be bothered doing a calibration session again, you can reload the session by downloading the file generated when you first did it (if you recorded the calibration session without entering a filename in the record box it will be called Unnamed with the date and time of the original session appended).  To download this file, see the [downloading saved sessions](#downloading-saved-sessions) section below.

With the bell at stand, press/click the record control.  Type an appropriate filename in the box that appears and then click the "Start Recording" button. 

You should see the status line at the bottom of the screen start counting.  If you see an error complaining about the bell not being at stand or moving, try again.  If the bell really is at stand and the device thinks it isn't let me know (it is possible that there are some very unusual bells out there with strange angles for standing the bell).

Once you see the status line counting, the ringer can start ringing.

There is a live view of what is happening on the bell.  Have a look at this screen:

![Recording session](https://github.com/BBUK/Bell-Boy/blob/master/images/Playback.png)

The bell in the middle of the main part of the screen is animated and shows the live position of the bell.  Just under the bell are two numbers, one preceded by "H" and the other by "B".  These are the timings of the handstroke and backstroke halves of each stroke in seconds.  See the [comparing strokes](#comparing-strokes) section later which describes the main usefulness of this facility. 

Once the session has finished press the stop button.  (It is easier if the session finishes with the bell at stand, just as it normally would).  The device then does some calculations on the session and the status line should report on the number of strokes found.  In these calculations, there are some assumptions made about how bells behave.  These should be sensible assumptions but if you regularly see something like "Funny swing found" then let me know.  Note that the device will work if you record a ringing down session but it will get a bit confused so don't expect it to properly count the number of strokes.

Notes:
(1) If you choose a filename that already exists on the device then the old file will be silently overwritten (i.e. without warning).
(2) There are some forbidden characters for filenames and if you try to start a recording with any of these characters and warning will appear.  
(3) I commonly use date, bell number, ringer and method for filename so it will be something like "2202-1-Peter-BobDoubles" but you can use anything you like.  There will be a lot of recordings on the device so some consistency might be useful.

## Downloading saved sessions
Every session you record will be saved.  It will either be saved using the file name you give when starting the recording or (if no file name was provided) it will be given a "unnamed" filename with the date and time appended.

To download a previously recorded session, press the cloud download button, select it from the pop up box that appears and then press open.

![File Screen Guide](https://github.com/BBUK/Bell-Boy/blob/master/images/FileDownload.png)

The status bar at the bottom of the screen will start counting the samples that it has loaded and when it has stopped the number of full strokes found will be displayed (much as for a recorded session).

Note that downloaded sessions should have calibration applied to them after they have been downloaded.  This is carried out in the same way as in the [calibration session](#a-calibration-session) section above (press settings and then calibrate).

Note:
It is possible to delete the recorded sessions or to upload sessions recorded on another Bell-Boy but this can not be done through the web interface and is instead done over "Windows Explorer" or another file browser with equivalent CIFS functionality.

## Playback a session
With a session loaded it can be played back.  Just press the play control.  You can pause the session during playback by pressing the pause control.  Press the pause control again to resume playback.

The playback speed can be adjusted. See the [settings](#settings) section below.

## Skipping through a session
One a session has been recorded (see above) or loaded (see directly above), it can be analysed stroke by stroke.

With a session loaded, press/click either of the skip forward or skip back buttons.  You should see a display like this:

![Strokes](https://github.com/BBUK/Bell-Boy/blob/master/images/StrokeByStroke.png)

The number in the middle of the main part of the display is the stroke number (one being the first stroke in the session).  The "H" and "B" numbers beneath this are the timings for the handstroke and backstroke halves of the stroke.

Note that in order to present the most useful information there is an interaction with the pull strength parts of the display and the stroke timings which may at first appear illogical.  I have defined each stroke as starting when the bell starts falling at handstroke.  The first stroke of any session, therefore, will have nothing in the backstroke check section of the display (the bell starts at stand).  Each stroke has four components which are (in order) handstroke pull, handstroke check, backstroke pull and backstroke check.

Because ringers are used to feeling the backstroke check and handstroke pull as all part of the same thing (it is just a pull on the rope managing the rise of the bell and its subsequent falling), these are next to each other on the display. The possibly confusing bit is that when, say, stroke two of a session is being displayed (number "2" in the middle), the backstroke check on the leftmost side of the screen is the end of stroke 1 (remember the stroke starts at the start of handstroke pull).  Looked at another way the four main sections of the screen will show the backstroke check part of stroke 1 and the handstroke pull, handstroke check and backstroke pull sections of stroke 2.

The stroke timings, however, operate differently when stroke 2 is displayed the handstroke timing (with the "H") is measured from the start of handstroke pull to the end of handstroke check of stroke 2 and the backstroke timing (with the "B") is measured from the start of backstroke pull to the end of backstroke check of stroke 2 (even though the backstroke check of stroke 2 is not displayed).

## Comparing strokes
The most important part of the Bell-Boy's software is the ability to compare sessions.  This works by overlaying the readings from one session onto another.  The overlaid session appears in yellow.

A typical usage would be to either record a new session of a method or load a previously recorded session of a method, place it on the overlay and then record a ringer playing the same method.  See this picture:

![Stroke comparison](https://github.com/BBUK/Bell-Boy/blob/master/images/StrokeComparison.png)  

Of course, a method in a particular ringing session may not start at the same time as in another session in which the method is being rung.  The band could be settling down in rounds longer before the method is called.  This means that there should be a way of aligning the two sessions.  This is done using the pink skip selection control.

This control has three settings main only (white), overlay only (yellow) and both (white and yellow).  The setting chosen here affects what the skip forward and skip backward controls do.

Let's try this.

Record a new session on the bell or load a previously recorded session.  Calibrate it and then press either of the skip forward or skip backward buttons to show a particular stroke.  Then press the yellow heart control.  You will see the yellow overlay appear.  This will be directly on top of the main (white) display, so you won't see any difference between the two strokes.  Now press the skip forward button again, the main (white) display should move forward a stroke but the yellow (overlaid) display should stay as it was.  You can keep track of which stroke is displayed using the numbers in the centre of the main display.

Press the skip selection control (it should change from having a white "eye" to a yellow "eye").  Press the skip forward button again.  The main display should be where it was and the yellow overlay should change.

Press the skip selection control (it should change to have a white and yellow "eyes") and press the skip backward control.  Both main (white) and overlay (yellow) strokes should change.

Press the skip selection control again and it will change back to just having a white "eye".

The general usage for this functionality is to load a session, calibrate it, load it onto the overlay and then record or load another session, calibrate that and then compare the two stroke by stroke by first arranging the two sessions so that the relevant method starts are aligned (it might be stroke 6 for one session and stroke 8 for the other - it just depends on when the method start is called).

Note:
A calibration value should be valid forsolong as the device is on.  If you download a session, however, then the stored calibration value is reset (and you should recalibrate).  Calibrating a loaded session will not affect a session that is stored on the yellow overlay (it has its own calibration value stored).  Whilst I could automate the calibration process I decided not until I know more about how calibration values change across bells.

## Settings
To open this pop-up, just press the settings control.  You will be familiar with the calibration button at the bottom of the pop up box.  Let's look at some of the other controls.

![Settings](https://github.com/BBUK/Bell-Boy/blob/master/images/Settings.png)  

Some ringers have a problem with letting the bell rise high enough, particularly at backstroke.  The target angles setting will put green lines on the display giving the ringer something to aim at.

The angles section here selects the range of bell angles to display on the screen.

The playback speed alters the speed of playback(!).

The scale control decides the full scale range of the main display.  300 works well enough but others may be better.  The number is acceleration in degrees per second per second.

## Shutdown
You can shutdown the Bell-Boy in two ways.  The first is by holding the power button on the front of the device down for five or six seconds (and the device should then shutdown within the next 30 seconds).  The second is to select the power control in the web interface and then press OK in the resulting pop-up.

You should not power down the Bell-Boy by removing its batteries unless the other methods of powering down have not worked.  The software running on the Bell-Boy needs to be cleanly shut down and whilst removing the batteries might appear to be OK nine times out of ten, there is a possibility of corrupting the software on the devices SD card (resulting in a failure to start up and requiring a re image of the SD card or a replacement SD card).

## Power and battery
Your Bell-Boy should only be powered with NiMH (nickel metal hydride) or NiCad (nickel cadmium) rechargeable batteries.  The higher voltage presented by non-rechargeable batteries could overstress or break certain components in the Bell-Boy.

The batteries should last at least 5 hours.  If the battery power gets too low, then the Bell-Boy will automatically power down.  If you have the web interface open then you will see "Low battery warning" appearing in the status bar, this is a five minute warning of an impending automatic shutdown.  

## Updating the software on your Bell-Boy

[To follow - I need to provide a way of easily updating the software on the Bell-Boy, perhaps by detecting a connection over an Ethernet cable and then downloading and executing an update script from here]