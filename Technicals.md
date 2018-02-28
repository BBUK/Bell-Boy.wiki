# Why did I do this?
Tower bell ringing needs lots of practice to do well.  

It is true that, fundamentally, you are just pulling on a rope (called a sally in the parlance) but you have to pull just hard enough to allow your bell to be properly controlled and accurately enough so that you are in time with all the other ringers in your band.  Many people struggle to learn the art and I am a case in point in that I started to learn to ring but gave up (as too many do) after a few months.

To give non-bell-ringers an idea of what's involved, the bell starts with its open end down.  The bell is then "rung up" through successive pulls on the sally each pull taking the open end of the bell higher until the open end can point straight up (at "balance"), the bell is taken a bit beyond the balance point (about 10 degrees) and the arrangement is such that a wooden piece (called a stay) rests against another piece of wood called a slider and the bell can then rest at the point (and the ringer can take hands off the sally).  The bell is now "up" and is ready to be rung.

To ring the bell, the ringer pulls the sally, taking the bell off the stay, through the balance point and the bell then falls by gravity and rises to the other side.  The bell ringer then controls the rise of the bell by using the sally to check the speed of the bell so that it just about reaches the balance point and then continues the pull to take the bell down again.    The arrangement is such that the slider allows the bell to go slightly beyond the balance point on each half of the stroke.

A nice diagram showing the arrangement is [here](https://www.bellsofstmarys.org.uk/information/bell-ringing). 

An [article](http://www.jaharrison.me.uk/New/Articles/PullometerChallenge.pdf) in "The Ringing World" magazine was pointed out to me in January 2017.  This describes the author's efforts in making and trying to get others to make a "pullometer" to measure the how hard the sally is being pulled.

# Investigations
The problem described by the pullometer article is exactly up my street and the prize on offer would make the challenge even sweeter.  I thought through two possible solutions, one using a camera to measure how the bell was rotating and one using an accelerometer/gyro device.  The former was quickly dismissed as I watched a youtube video of someone doing something similar using openCV to analyse a rotating image (exactly what I was going to do) - the resolution and accuracy did not seem good enough.  So I proceeded to develop an accelerometer/gyro solution.

I had played with accelerometers before on (mostly on Sunxi devices) and a quick proof of concept using an arduino, an MPU6050 IMU and a Bluetooth transceiver glued together with some code from i2cdevlib (see github) showed what I thought to be quite remarkable data.  

![Initial data graph](https://github.com/BBUK/Bell-Boy/blob/master/images/InitialData.png)

Most of this is a sine(ish) wave which is what you would expect from a body mostly rotating under the effect of gravity but the left side of the plot clearly shows strokes where the ringer was ringing too hard and too soft and you could even see the effect on the bell sounding (there was a big jump in the acceleration of the bell and quite a lot of vibration in the right side of the graph).  This was enough to convince me that the accelerometer solution was a good one.

The main problem with this data was that it was not the (mostly) sine wave I was expecting.  The wave is not balanced (the peaks are at different levels), the crossing point towards the centre of the graph should be at exactly 180 degrees (or where the bell is facing with its open end directly to the ground) and, towards the right side of the graph, the plot drops below the axis much earlier than I was expecting.  Some (but not all) of the "strange" effects could be explained by excessive smoothing of the IMU data (a normal complementary filter would introduce a delay in rapid changes to the data, especially when the bell is moving at its fastest).  Nearly all of my efforts in 2017 were to obtain data properly showing the gravitational motion of the bell so that I could subtract this element of motion from the data, leaving something that had some bearing on how strongly the rope was being pulled.

# The journey
What followed was a course of experimentation and learning on how to properly use IMU sensors to get good data.

For those that don't know the cheap IMU sensors you can buy from anywhere for a few pounds or less have three gyroscopes and three accelerometers each pointing on one of the x, y and z axes.  The gyroscopes are accurate in the short term but drift, so are less accurate in the long term (a second or two has a measurable drift - simply integrating the gyro data will fail after a few seconds).  The accelerometers produce a very noisy signal but when averaged over many samples (50-100 or so) produce quite accurate results.  The gyros are thus accurate in the short term but inaccurate in the long term and the accelerometers are inaccurate in the short term but accurate in the long term (after much averaging).

The difficulty is that to work out what angle the bell is at the accelerometers on the device need to know which way is down.  For most applications (tablets, drones, balancing robots etc) this is done by working out the pull of gravity on each of the three accelerometers and then doing some trigonometry.  The problem was that the pull of gravity was being "corrupted" by the motion of the bell so I was faced with a chicken and egg problem.  I could not remove the effect of gravity from the motion of the bell until I knew the angle the bell was at and I could not work out the angle of the bell unless I knew the effect of gravity.

I did know one thing however, the bell system is really simple (much simpler than a spaceship, aeroplane or a drone) and there are actually six "known points" in each stroke and (in theory) any of these can be used to provide a fix as to the angle at which the bell is really at.  When the bell moves from rotational acceleration to deceleration at the hand- or back- halves of the stroke the bell should be with its open end facing directly towards the ground. The other four fix points are with the open end of the bell exactly parallel with the ground which is where the bell's acceleration or deceleration is greatest. This knowledge vastly eased my experimentation because I could tell the difference between a good system (i.e. giving what should be the accurate data I wanted) and a bad system just by looking at the data.

Much work has been done by many people cleverer than me to combine accelerometer and gyro signals in such a way that orientation information (i.e. which way the device is pointing) can be created using the strengths of each of the sensor types whilst avoiding their weaknesses.  Most of these use Kalman filters.  There is lots of code and are lots of online explanations of the Kalman filter but it is quite a complicated thing.  The best explanation I found was [here](https://home.wlu.edu/~levys/kalman_tutorial/).

The code out there, whilst incredibly useful, did not solve my problems.  It seems that not all Kalman filters out there are created equal.  Some produce really good data with slight perturbations (a few degrees from horizontal) which is ideal for a drone or a balancing robot but they seemed to fall down when dealing with the rapid motion and acceleration of the bell (about 1000 degrees per second per second maximum acceleration and 500 degrees per second maximum (angular) speed).

After struggling with this for a while, I eventually gave up and tried a more complex solution which involved using two IMUs each mounted on opposite sides to the axle of the bell along the same diameter.  The IMUs were mounted such that gravity would pull in the same direction on each of them but that tangential acceleration would pull in opposite directions.  Separating out gravity was then case of just adding the two accelerometer readings (and dividing by two) to have a gravity-only signal and subtracting the two readings (and dividing by two) to have a tangential acceleration-only signal.  This worked well but there were quite a few things to look at:

(a)	the IMUs I was using at the time (MPU6050s in a GY-521 breakout) were running on their internal clocks, these are quite accurate but not perfectly so and inevitably, one MPU6050 is producing data at a slightly higher rate than the other.  The worse case I saw was with a 50hz sample rate, one additional sample was being produced by the faster running MPU6050 every 10 or so seconds.  The solution I adopted to keep things in sync was quite simple in the end, the MPU6050s have a FIFO and I could see how many samples were in the FIFO awaiting being pulled, so I just detected when there were more samples awaiting processing in one of the MPU6050s and did a dummy read on that MPU6050 (effectively ditching a sample).  If you look over the code for the Bell-Boy, you will see that I have done a similar thing for the NXP devices I am using now, they have separate FIFOs for the gyro and accelerometer and sync between them needs to be maintained). 

(b) the two sensors had to be pretty accurately positioned in terms of orientation and distance from the axle of the bell. Mathematical adjustments could be easily applied of course but I could not find a way to adjust for orientation in a way that was automatic and required minimal user calibration.

(c) the device became much harder to construct (and I wanted a device that could be made by anyone).

I experimented with a few different devices:

![Different devices](https://github.com/BBUK/Bell-Boy/blob/master/images/DifferentDevices.JPG)

The best (in terms of the best data) was the one with the bar clamp which was designed to be clamped to the headstock and arranged so that the two black boxes are on opposite sides of the bell axle.  I did, however, learn quite a lot in the process and was able to come back to a single IMU solution.

The single IMU solution used a FXOS8700 and FXAS21002 on a single [breakout](https://www.adafruit.com/product/3463) board 
and used an extended Kalman filter from [here](https://github.com/hhyyti/dcm-imu).  In addition, for angular acceleration, I simply applied differentiation to the gyro readings.  The result was really transformative and I was getting sub-degree accurate data.  With this new approach, I could adjust for gravity and gravitational effects in a way I was happy with.  Here is a plot of the result - the red line is raw data before gravity adjustment and blue is after adjustment.  (The plot is much noisier than the initial one above because I am applying much less smoothing).

![Plot](https://github.com/BBUK/Bell-Boy/blob/master/images/figure_2.png)

Overall, the results from a single sensor approach were now comparable to the two sensor solution but the device would be much easier to construct.   The dual IMU solution would be, I think, still the best approach for a scientific or engineering analysis.  

# How it all works together

In essence the Bell-Boy is a Raspberry Pi zero connected to an IMU and some power circuitry.  It has a standard installation of Arch Linux on it and all packages and configuration is undertaken by a single script ([setupBB.sh](https://github.com/BBUK/Bell-Boy/blob/master/setupBB.sh)).  The software comprises a front end and a back end.

### The front end
The first attempt I had to create a front end was .NET based.  This still used raw data pumped from an Arduino over Bluetooth and rejigged it for display.  Because of various problems I had with this version of the front end, with Bluetooth range and because I wanted the front end to be compatible with all types of devices, I decided after about a month to do this the right way and get the front end browser-based.

The best way to achieve this was to use a battery powered Pi attached to the bell to create its own wifi network and serve the web page and data to the device which would use JavaScript to present things to the user in a friendly manner.

HTML5 was a must because canvas elements enable real-time graphics to be displayed.  Data also needed to be pumped to the browser in real-time and for that I would need a technology I had never used before, websockets.

The resulting front end is some pretty simple HTML and a pretty big chunk of Javascript that takes care of pulling data from the device and displaying to the user.

The data that is pulled from the device is either live data (data as the bell is being rung) or a previously recorded sample (downloaded to the device).  The format of the data is as follows:

`A:xxxx.x,R:xxxx.x,C:xxxx.x`

A= angle, R=angular rate and C=angular acceleration (all in degrees and seconds)

I internally measure angle by having zero degrees as the bell at balance at handstroke and 360 degrees as the bell at balance at backstroke. Thus the entire range of the bell is about -10 to +370 degrees.

### The back end
The Pi on which the back end runs is configured in a reasonably standard hostapd configuration to create its own wifi network.  A webserver/websocket handler serves both static pages and deals with the websockets.

I tried a few different webserver/websocket servers  but settled on websocketd (see [github](https://github.com/joewalnes/websocketd)) as it had a nice interface (communications via stdin and stdout).

### Data from the IMU
I originally used Python for the code to pull data from the IMU.  This worked well but I could not really get about 50 samples per second.  After experimenting with the dual IMU solution, the single IMU version would need a higher sample rate so that I could introduce some smoothing to the data without introducing too much delay.  This resulted in a bit of C code in [bb_dcmimu.c](https://github.com/BBUK/Bell-Boy/blob/master/bb_dcmimu/bb_dcmimu.c).

This uses the standard Linux smbus handlers to pull data from the two sensors (gyro and accelerometer) on the IMU, puts them into the extended Kalman filter, takes the result of that and formats it for presentation to the websocket server and that pushes it onward to the browser JavaScript.

The code also take commands from the browser JavaScript so that it knows when to start taking samples or doing anything else such as uploading a previously recorded session.  Have a look at the comments to the code where the various commands and parameters are described.

Note that I don't rely on the Kalman filter absolutely to measure angle.  I use two of the six fix points referred to above to "nudge" the Kalman results slightly.  This improves the accuracy of the angle measurement and hence the accuracy of the gravity extraction algorithm.

The Bell-Boy takes and processes samples at a rate of 200 per second.  Nowhere near this level is needed for the user (about 20 samples per second would be enough) BUT such a rate makes it easier to apply corrections to the reported angles of the bell and allows for a fair amount of smoothing to be applied without unduly affecting the responsiveness of the system.  100 samples/sec would probably be enough but at 200 I am only stressing the Pi's CPU at about 25% so, so, ther's  not really a reason to change, although I might reduce the rate at which data is sent to the browser to help reduce wifi bandwidth requirements.

I could probably take the sample rate up to 400/sec but not with the NXP-based IMUs I am presently using because their FIFO's are pretty small (32 samples) and a switch to another process by the kernel could easily result in an overflow.  I do want to experiment further with this and you will see that the PCBs I have designed have mounting positions for MPU6050-based GY-521 breakouts and I may go back to these because they are really well characterised and have bigger FIFO buffers (about 85 samples). 

### Power
The Pi had to be battery powered and the user needed to have a way of switching the device on and off.  Even though power-off SD card corruption seems to be much rarer now than with the first Pi and kernel, I still don't like just removing power from the Pi and would rather have a controlled shutdown followed by a power-off.

Early versions of the device used a LiPo and one of the brilliant Adafruit LiPo boards (PowerBoost 1000C).  I decided, however, that if anyone else wanted to build one of these devices then lithium batteries were probably not the best way to go.

The result uses ordinary AA NiMH batteries and a power converter from Pimoroni.  I have supplemented this with a few diodes, a couple of resistors, a LED and a switch to implement full power control.  The solution uses the Pi kernel provided GPIO power off overlay so that the Pi can indicate when power should be maintained to it and when it should be powered off and a custom overlay (gpio-pull) that is used to pull down one of the GPIO pins on the Pi so that it can detect when the power button is pressed (pressing the power button when the Pi is powered signals that the user wants to power off the device).  There is also low battery detection (which triggers a bit too early for NiMH rather than LiPO batteries).  All this is controlled by a short bash [script](https://github.com/BBUK/Bell-Boy/blob/master/powermonitor.sh).

Note: It is possible to redesign the circuitry of the Bell-Boy to be more tolerant of non-rechargeable (1.5V) batteries, it is simply a case of adding a zener clamp to the part of the circuit that detects whether the power button is pressed. Another thing to investigate is to use the bootloader functionality in the RPi to switch the device on and off (works by shorting pins 5 and 6).
