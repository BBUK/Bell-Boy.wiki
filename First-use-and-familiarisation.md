First of all note that I have gone into quite some detail on this page, I have done so primarily to be as clear as I can be on the Bell-Boy device's functionality (and its limitations) - if anyone wants (or wants to write) a quick start page then let me know (or submit a PR).

# So, what do you do with your assembled Bell-Boy?
The first thing to do is to check whether it is working properly.  With your computer, laptop or tablet at the ready and with the Bell-Boy device by your side (i.e. not attached to a bell), press and hold the power button for about 5-6 seconds.  The green led should light.  You then should release the power button.  If the green led is not lighting it means that either the Raspberry Pi is not booting (probably a problem with the image on the SD card) or the device has not been assembled correctly.

If the green led lights, the device is booting, and you should give it a minute so to do.  Go to your computer, laptop or tablet and scan for available wifi networks.  You should see one called "Bell-Boy".  Connect to that network.  Accept any warnings about the network being insecure.  If you are asked about the type of network this is, choose "office" or "public" to ensure that the files on your laptop or tablet are not shared with anyone else that is also connected to the network.  If you are sure that you have not shared any files or folders on your laptop, then feel free to select "private" as the network type.

Once connected to the Bell-Boy's wifi network, go to your browser and navigate to (i.e. type in the address bar) 10.0.0.1 (http://10.0.0.1 also works).  You should see the following page after a few seconds:

![Home screen image](https://github.com/BBUK/Bell-Boy/blob/master/images/mainscreen.png)

If you are quick you will see some text at the bottom of the screen, the first saying the link is open, then one talking about giving the current date (this is the browser telling the Bell-Boy the date and time so that it knows how to name certain files) followed by something about receiving a sample period (this is an initial bit of self-calibration, the IMU sensor in the Bell-Boy device, whilst remarkably accurate, needs some baselining to obtain its best accuracy).  The sample period should be around 5ms but readings within +/- 2.5% or so of this are fine.

If you didn't see these messages, it is not important for using the device but feel free to refresh the page.  You will see these messages as the page reloads.  Be aware than every time the page refreshes in this way, the software on the Bell-Boy device is completely restarted and so it is a useful way of getting things back on track if the software appears to be stuck.  If you don't see these start-up messages, or see a message about the IMU not being connected, then you have a fault around the connection between the Raspberry Pi and the IMU device.

# Everything looks OK, what do I do next?

Here is a guide to the home screen:

![Main Screen Guide](https://github.com/BBUK/Bell-Boy/blob/master/images/MainScreenGuide.png)

You will see that vertically, it is split into four areas:
* At the top is the main display, split into five parts, handstroke check, handstroke pull, backstroke check and backstroke pull. There is also a small section in the middle showing (when a session is being recorded or played back) timing information and an animated bell.  More on all this later.
* Below that is a time display area.  To be honest, this is pretty much useless.  It was intended to show the pull on the rope against time but it is really difficult to interpret. The main plot is much better!  I have preserved this for the time being as one thing I do want to develop is some active feedback "video game" style with scrolling messages or advice and encouragement.
* Below the time display is a set of control buttons.  These are set up such that they are grey if they are not available (i.e. can't so anything) and coloured if they are available (i.e. will do something).  If you have a laptop or a computer, hovering the mouse over each of these buttons will cause a tooltip to pop up with a brief explanation of the function of each of the controls but you will not be able to see these if you are using a tablet.
* At the bottom is a status bar displaying temporary messages

Next, let's try loading a previously recorded file.  If the SD card was prepared in accordance with the instructions on the assembly page then a sample file should be available for you to experiment with.  Click the download icon (the one with a cloud with a down arrow).  You will be presented with a screen like this.

![File Screen Guide](https://github.com/BBUK/Bell-Boy/blob/master/images/FileDownload.png)

Click the down button in the selectbox and choose the "FirstSample" file.  Then click open.  You will see a lot of things happening.  The status line will start counting the downloading of the file to your computer and the coloured control buttons will go grey (indicating that you can't do anything until the file has completed downloading).  When the file has completed downloading a message about the number of samples downloaded and the number of strokes found will be shown and the screen should look like this:

![File Screen Guide](https://github.com/BBUK/Bell-Boy/blob/master/images/FileLoaded.png)

You will see that more of the controls are now coloured and therefore available.  Press the play icon (the green control with a right pointing arrow on it).  This starts the playback of the loaded sample.  The first thing you will notice is white areas appearing in the main display area and an animated bell in the middle of the area.  These areas show the acceleration experienced by the bell and the position of the bell as it changes.  At this stage, however, the white areas are showing pretty much garbage because they are not only showing how hard the rope is being pulled but also the (many times greater) effect of gravity pulling the bell down.  The gravitational effects have to be removed first.  

To remove gravitational effects, wait for the sample to stop playing or press the green stop control (it is a square where the play control was previously).  Then press the settings control (the pink(ish) cog) and you should see this screen:

![Settings Screen](https://github.com/BBUK/Bell-Boy/blob/master/images/Settings.png)
 
At the bottom of the box that has appeared you will see a calibration button.  Click it. The button should change so that it shows a number.  Whilst this number is not important for the day to day usage of the Bell-Boy device (see the technicals page - to follow) for more detail of what it represents, it is important to understand how to use the calibration.

Press play again, the white ares of the display will now be more defined and fill less of the main display area.  This is now much closer to just displaying the pull on the rope.

Each time a file is loaded the Bell-Boy will need to go through calibration (by clicking the calibrate button in the settings menu).  The calibration value is, however, sticky. After a file has been loaded, the relevant number will be retained until calibration is carried out again or another file is loaded.  If you subsequently start a recorded session or a live session (after loading a file and calibrating using that file), then the calibration value will be used for that session.  This enables you to use a previously saved recording to calibrate a bell for training use.

# How can I analyse a recorded session?
If the sample session you loaded (and calibrated) is still playing, press stop.  Press the skip forward button.  The centre area of the main session will show a "1" for the first stroke and the handstroke pull, backstroke check and backstroke pull areas of the main display will have white areas in them.  The backstroke check area will not have anything there because the first stroke always starts at stand.

Look closer at the main display area.  You will see some thin red vertical lines.  These represent the angle of the bell.  The middle of each of the two halves of the main display show a reading of -10 degrees this is 10 degrees over balance at each of handstroke (left) and backstroke (right).  Moving away from the -10 degree point you will see the "TDC" markers.  These represent top dead centre, i.e. the open end of the bell facing straight up.  You will see other markers showing the bell as it moves down away from the TDC points.

The strengths (and weaknesses) of the representation I have chosen for the Bell-Boy device may not be immediately apparent.  What is shown on the display is a measure related to pull strength at each angle of the bell (a profile of the pull against angle).  It easily shows someone not letting the bell rise high enough or letting it rise too high and them overpulling.  Smooth or uneven pulls are easily seen.  Most importantly, changes are more clearly seen because all the ringers we have seen consistently let the bell rise less or more depending on whether they are changing up or down during a method.  What is not apparent from this representation is the time that a ringer allows the bell to balance before bringing it down (although see the main user guide because the timing for each half stroke **is** shown in the centre area of the main display).

# A bit of fun

The last familiarisation exercise involves simulating what happens when the device is attached to a bell.  Place the device on a flat surface and press the "live" control (the one that looks like a light bulb).  You should see something like "Bell not at stand - aborting" appear for a few seconds in the status line.  This message appears because the device will not allow analysis of a ringing session unless it thinks it is attached to a bell at stand.  Let's try to trick the device.  Put the device half on a magazine or something similar like this:

![Magazine mount](https://github.com/BBUK/Bell-Boy/blob/master/images/DeskRotate.png)

The aim is to have the device at between two or twenty degrees from horizontal.  Press the live control again.  You should see some numbers counting up on the status line and a little bell in the centre of the main display.  Now, rotate the device in the direction of the arrow in the picture above, you should see the animated bell move in time to your movements!

Press stop.  Click the file download button.  You should see somewhere in the drop down box a file called Unnamed with the current date and time.  That is a recording of the session you just had but don't try to calibrate it or anything, the calibration process only works with a recording on a real bell.

We've finished this familiarisation session and the last thing to do is the switch the device off. There are two ways of doing this.  The first is through the browser interface.  Try that now by clicking the power control and in the box that pops up, click OK to confirm.  You will see the green light on the device switch off within about 30 seconds or so.

The other way to switch the device off is by holding the power button down for about 5 seconds (and again the device should switch off in the next 30 seconds or so).