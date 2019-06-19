First of all note that I have gone into quite some detail on this page, I have done so primarily to be as clear as I can be on the Bell-Boy device's functionality (and its limitations) - if anyone wants (or wants to write) a quick start page then let me know (or submit a PR).

# So, what do you do with your assembled Bell-Boy?
The first thing to do is to check whether it is working properly.  With your computer, laptop or tablet at the ready and with the Bell-Boy device by your side (i.e. not attached to a bell), press and hold the power button for about 2 seconds.  The led should start flashing red.  This shows that the device is powered up and you can release the power button.  After a few seconds the led should start flashing green.  This shows that the Raspberry Pi is booting up.  If the green led is not flashing it means that either the Raspberry Pi is not booting (probably a problem with the image on the SD card).  After about 30 seconds the green led will flash irregularly and then intermittently - this shows that the device is fully booted and is ready to use.

Go to your computer, laptop or tablet and scan for available wifi networks.  You should see one called "Bell-Boy".  Connect to that network.  Accept any warnings about the network being insecure.  If you are asked about the type of network this is, choose "office" or "public" to ensure that the files on your laptop or tablet are not shared with anyone else that is also connected to the network.  If you are sure that you have not shared any files or folders on your laptop, then feel free to select "private" as the network type.

Once connected to the Bell-Boy's wifi network, go to your browser and navigate to (i.e. type in the address bar) 10.0.0.1 (http://10.0.0.1 also works).  You should see the following page after a few seconds:

![Home screen image](https://github.com/BBUK/Bell-Boy/blob/master/images/mainscreen.png)

If you are quick you will see some text at the bottom of the screen, the first saying the link is open, then one talking about giving the current date (this is the browser telling the Bell-Boy the date and time so that it knows how to name certain files) 

If you didn't see these messages, it is not important for using the device but feel free to refresh the page.  You will see these messages as the page reloads.  Be aware than every time the page refreshes in this way, the software on the Bell-Boy device is completely restarted and so it is a useful way of getting things back on track if the software appears to be stuck.  If you don't see these start-up messages, or see a message about the IMU not being connected, then you have a fault around the connection between the Raspberry Pi and the IMU device.

# Everything looks OK, what do I do next?

Here is a guide to the home screen:

![Main Screen Guide](https://github.com/BBUK/Bell-Boy/blob/master/images/MainScreenGuide.png)

You will see that vertically, it is split into four areas:
* At the top is the main display, split into five parts, handstroke check, handstroke pull, backstroke check and backstroke pull. There is also a small section in the middle showing (when a session is being recorded or played back) timing information and an animated bell.  This is described further in the user guide.
* Below that is what I have called the stave (because it looks a bit like a musical stave).  This area of the screen presents an overview of a ringing session, displaying 12 or more strokes at a time (the actual number depends on the width of your screen).  It uses bars to represent: (a) timing of the strike (the position of the bar on the vertical axis); (b) a measure of pull strength (the height of the bar); (c) the the highest angle the bell reached on each half stroke (how much the bar is internally shaded) and (d) whether we are looking at handstroke or backstroke (a little line to the left or the right of the bar.
* Below the time display is a set of control buttons.  These are set up such that they are grey if they are not available (i.e. can't so anything) and coloured if they are available (i.e. will do something).  If you have a laptop or a computer, hovering the mouse over each of these buttons (or pressing and holding on an iPad) will cause a tooltip to pop up with a brief explanation of the function of each of the controls.
* At the bottom is a status bar displaying temporary messages

Next, let's try loading a previously recorded file.  If the SD card was prepared in accordance with the instructions on the assembly page then a sample file should be available for you to experiment with.  Click the download icon (the one with a cloud with a down arrow).  You will be presented with a screen like this.

![File Screen Guide](https://github.com/BBUK/Bell-Boy/blob/master/images/FileDownload.png)

Click the down button in the selectbox and choose the "FirstSample" file.  Then click open.  You will see a lot of things happening.  The status line will start counting the downloading of the file to your computer and the coloured control buttons will go grey (indicating that you can't do anything until the file has completed downloading).  When the file has completed downloading a message about the number of samples downloaded and the number of strokes found will be shown and the screen should look like this:

![File Screen Guide](https://github.com/BBUK/Bell-Boy/blob/master/images/FileLoaded.png)

You will see that more of the controls are now coloured and therefore available.  Press the play icon (the green control with a right pointing arrow on it).  This starts the playback of the loaded sample.  The first thing you will notice is white areas appearing in the main display area and an animated bell in the middle of the area.  These areas show the acceleration experienced by the bell and the position of the bell as it changes.  You will also see strike bars moving in from the right of the screen. 

# How can I analyse a recorded session?
If the sample session you loaded is still playing, press stop.  Press the skip forward button.  The centre area of the main session will show a "1" for the first stroke and the handstroke pull, backstroke check and backstroke pull areas of the main display will have white areas in them.  The backstroke check area will not have anything there because the first stroke always starts at stand.

The stave area will show stroke 1 in the centre and subsequent strokes to the left.  The stroke numbers are in white.  Each stroke has two bars associated with it.  The bar with the line to the left shows the handstroke and the bar with the line to the right shows the backstroke.  The height of each bar is a representation of the work done on the pull (the stronger and longer the pull the taller the bar).  The vertical position of the centre of the bar shows the timing (the first red line above and below the white line represents a timing of one beat - below the white line showing a fast change and above the white line a slow change.  The centre white line represents the peal rate.  The internal shading of the bar shows the maximum height reached by the bell - a half shaded bar (no matter its height) shows the bell has reached top dead centre. 

Look closer at the top display area.  You will see some thin red vertical lines.  These represent the angle of the bell.  The middle of each of the two halves of the main display show a reading of -10 degrees this is 10 degrees over balance at each of handstroke (left) and backstroke (right).  Moving away from the -10 degree point you will see the "TDC" markers.  These represent top dead centre, i.e. the open end of the bell facing straight up.  You will see other markers showing the bell as it moves down away from the TDC points.

# Navigating a session

If you click the skip forward and skip backward buttons, you will see the top display change to show another stroke and the stave display move accordingly.  The stroke in the centre of the stave display is the one that is shown in more detail on the top part of the display.  You can also navigate the session by clicking on the appropriate stroke on the stave.  Here is a picture of some plain hunting with 6 bells (5 hunting and the tenor remaining at the back).

![Plain Hunt](https://github.com/BBUK/Bell-Boy/blob/master/images/PlainHunt.png)

# A bit of fun

The last familiarisation exercise involves a little bit of "eye candy".  If it is on, first switch the device off.  You can do this from your browser or using the power button on the device.  If using your browser, click the red power icon and confirm that you want to power off when prompted.  If you push the power button on the device, you will see led start flashing red.  The device is switched off when the led stops flashing (there will be a sequence of rapid flashes immediately before).   

Now place the device on a flat surface with the logo facing you and the led down.  Press the power button.  After the device is powered up, connect to its wifi network and navigate to the page (10.0.0.1).  Wait about 30 seconds (not touching or moving the device) until you are prompted to raise the bell (yes, we are not attached to the bell, the user guide explains how to switch this message off if you need so to do).  Click the pink settings icon (the cog) and then the "Start Demo" button.  You will see an image of the device on the screen, pick up the device and rotate it around, you will see the image change in time with your movements!

Click the close cross (or anywhere outside the window) to exit the display.  You can then switch the device off as before.
