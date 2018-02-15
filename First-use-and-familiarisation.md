# How does it all work?
Like many pieces of technology, it is absolutely not necessary to understand completely how it works in order to use all of its functionality.  I will, however, using some terminology which deserves some explanation:

* Bell-Boy device - this is the device you have constructed.  The samples ones I have created are in orange boxes
* IMU - this is the small board on the back of the Bell-Boy device's PCB it has electronic gyroscopes (each measuring rotational velocities in one of the three axes) and three accelerometers (measuring acceleration - again one for each of the three axes).  The IMU used in the first version of the Bell-Boy device uses two NXP (Freescale) chips.  This is the best of all the ones that I tried but I am dependent on a single source of supply so I may move to another IMU device (based on a MPU6050) which has multiple sources of supply (the PCB is already designed for this alternative device). 
* Raspberry Pi - this is the computing device that is at the heart of the Bell-Boy.  It reads samples from the IMU, puts them through a mathematical process to obtain the angle of the bell, the rate at which it is rotating and accelerating and makes these available to a webserver also running on the Pi.  The server pushes data to the user's browser that does some further processing and then displays the result on the screen.

The most important thing to note is that the Bell-Boy device does not measure rope pull strength.  All it can measure is the rate at which the bell is rotating and the acceleration that the bell is experiencing.  These measurements have to be adjusted to get a useful reading which is analogous to rope pull strength.  The main adjustment that is presently made is gravity's affect on the motion of the bell.  There are other effects such as that of the clapper (whilst joined with one face of the bell and when striking), vibration and, yes, even the weight of the rope.  These are large effects and perfectly readable but they are dwarfed by the gravitational effect.  The main improvement I would like to make to the overall Bell-Boy system is to calibrate out not only gravity but also how the clapper affects the motion of the bell when joined with the inner face of the bell.

![Gravity and bells](https://github.com/BBUK/Bell-Boy/images/Image1.png)

Have a look at this image which shows 22 strokes of the bell overlayed on each other.  The angle of the bell is on the X axis (handstroke and backstroke are both plotted but you can't see the difference here because they are on top of each other).  The Y axis is the rotational acceleration of the bell.  The blue line is the raw reading showing all acceleration. You will see that it is mostly a sine wave which is what you would expect.  The red line shows the result after the effect of gravity has been removed.  It is mostly flat apart from four large spikes (which are strike related) and the extreme left and right of the plot which shows an accelerative effect at start of handstroke (left and above the axis) and at start of backstroke (right and below the axis). These small humps are what is of interest here as they are primarily caused by the pull on the rope. 

Although I have gone into quite some detail on this page, I have done so primarily to be as clear as I can be on the Bell-Boy device's functionality (and its limitations) - if anyone wants (or wants to write) a quick start page then let me know (or submit a PR).

If you are interested in the technicalities behind this project, first of all may I applaud your inner geek and then refer you to the [technicalities] page.  I will welcome any comments for improvement (best on the issues page of this project) and would especially welcome PRs which I will review as soon as I can.

# So, what do you do with your assembled Bell-Boy?
The first thing to do is to check whether it is working properly.  With batteries in the device, press and hold the power button for about 5-6 seconds.  The main green led should light.  You then should release the power button.  If the green led is not lighting it means that either the Raspberry Pi is now booting (probably a problem with the image on the SD card) or the device has not been assembled correctly - you are then into troubleshooting...

If the green led lights, the device is booting, and you should give it a minute so to do.  Go to your laptop or tablet and scan for available wifi networks.  You should see one called "Bell-Boy".  Connect to that network.  Accept any warnings about the network being insecure.  If you are asked about the type of network this is, choose "office" or "public" to ensure that the files on your laptop or tablet are not shared with anyone else that is also connected to the network.  If you are sure that you have not shared any files or folders on your laptop, then feel free to select "private" as the network type.

Once connected to the Bell-Boy's wifi network, go to your browser and navigate to (i.e. type in the address bar) 10.0.0.1 (http://10.0.0.1 also works).  You should see the following page:

![Home screen image](https://github.com/BBUK/Bell-Boy/images/mainscreen.png)

If you are quick you will see some text at the bottom of the screen, the first talking about giving the current date (this is the browser telling the Bell-Boy the date and time so that it knows how to name certain files) and something about receiving a sample period (this is an initial bit of self-calibration, the IMU sensor in the Bell-Boy device, whilst remarkably accurate, needs some baselining to obtain its best accuracy).  The sample period should be around 5ms but readings within +/- 2.5% or so of this are fine.

If you didn't see these messages, refresh the page (as you would for any other web page), the page will reload and after a few seconds you should see these messages.  If you don't see these messages, or see a message about the IMU not being connected, then you have a fault around the connection between the Raspberry Pi and the IMU device.  You are again into troubleshooting...

### Browser types
The Bell-Boy device is not that sophisticated but it uses two technologies in its communications with your browser, websockets and Javascript.  You need not know what these are

### A little word on security.
The Bell-Boy device is not designed to be secure, it is designed to be accessible and easy to use.  Anyone within range of its wifi network will be able to connect to it (it creates an open, unsecured wifi network).  If there is demand, I could pretty easily insert password protection both for the wifi network (and also for the windows file share (see later).  One one file needs to be changed. 