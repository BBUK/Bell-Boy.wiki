# Why did I do this?
Tower bell ringing needs lots of practice to do well.  

It is true that, fundamentally, you are just pulling on a rope (called a sally in the parlance) but you have to pull just hard enough to allow your bell to be properly controlled and accurately enough so that you are in time with all the other ringers in your band.  Many people struggle to learn the art and I am a case in point in that I started to learn to ring but gave up (as too many do) after a few months.

To give non-bell-ringers an idea of what's involved, the bell starts with its open end down.  The bell is then "rung up" through successive pulls on the sally each pull taking the open end of the bell higher until the open end can point straight up (at "balance"), the bell is taken a bit beyond the balance point (about 10 degrees) and the arrangement is such that a wooden piece (called a stay) rests against another piece of wood called a slider and the bell can then rest at the point (and the ringer can take hands off the sally).  The bell is now "up" and is ready to be rung.

To ring the bell, the ringer pulls the sally, taking the bell off the stay, through the balance point and the bell then falls by gravity and rises to the other side.  The bell ringer then controls the rise of the bell by using the sally to check the speed of the bell so that it just about reaches the balance point and then continues the pull to take the bell down again.    The arrangement is such that the slider allows the bell to go slightly beyond the balance point on each half of the stroke.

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

I did know one thing however, the bell system is really simple (much simpler than a spaceship, aeroplane or a drone) and there are actually six "known points" in each stroke and (in theory**) any of these can be used to provide a fix as to the angle at which the bell is really at.  When the bell moves from rotational acceleration to deceleration at the hand- or back- halves of the stroke the bell should be with its open end facing directly towards the ground. The other four fix points are with the open end of the bell exactly parallel with the ground which is where the bell's acceleration or deceleration is greatest. This knowledge vastly eased my experimentation because I could tell the difference between a good system (i.e. giving what should be the accurate data I wanted) and a bad system just by looking at the data.

 - ** theory is different to practice - the information about the simple motion of the bell is really useful approximation but the weight of the rope, frictional effects and the clapper and rope affecting the moment of inertia of the bell also have an effect.

Much work has been done by many people cleverer than me to combine accelerometer and gyro signals in such a way that orientation information (i.e. which way the device is pointing) can be created using the strengths of each of the sensor types whilst avoiding their weaknesses.  Most of these use Kalman filters.  There is lots of code and are lots of online explanations of the Kalman filter but it is quite a complicated thing.  The best explanation I found was [here](https://home.wlu.edu/~levys/kalman_tutorial/).

The code out there, whilst incredibly useful, did not solve my problems.  It seems that not all Kalman filters are created equal.  Some produce really good data with slight perturbations (a few degrees from horizontal) which is ideal for a drone or a balancing robot but they seemed to fall down when dealing with the rapid motion and acceleration of the bell (about 1000 degrees per second per second maximum acceleration and around 450 degrees per second maximum (angular) speed).

After struggling with this for a while, I eventually gave up and tried a more complex solution which involved using two IMUs each mounted on opposite sides to the axle of the bell along the same diameter.  The IMUs were mounted such that gravity would pull in the same direction on each of them but that tangential acceleration would pull in opposite directions.  Separating out gravity was then case of just adding the two accelerometer readings (and dividing by two) to have a gravity-only signal and subtracting the two readings (and dividing by two) to have a tangential acceleration-only signal.  This worked well but there were quite a few things to look at:

(a)	the IMUs were running on their internal clocks, these are quite accurate but not perfectly so and inevitably, one MPU6050 is producing data at a slightly higher rate than the other.  The worse case I saw was with a 50hz sample rate, one additional sample was being produced by the faster running MPU6050 every 10 or so seconds.  The solution I adopted to keep things in sync was quite simple in the end, the MPU6050s have a FIFO and I could see how many samples were in the FIFO awaiting being pulled, so I just detected when there were more samples awaiting processing in one of the MPU6050s and did a dummy read on that MPU6050 (effectively ditching a sample).

(b) the device became much harder to construct (and I wanted a device that could be made by anyone).

I experimented with a few different devices:

![Different devices](https://github.com/BBUK/Bell-Boy/blob/master/images/DifferentDevices.png)

The best (in terms of the best data) was the one with the bar clamp which was designed to be clamped to the headstock and arranged so that the two black boxes are on opposite sides of the bell axle.  I did, however, learn quite a lot in the process and the first version of the Bell-Boy was able to come back to a solution that did not really need to have the two IMUs mounted that way.  Here is a sample plot from the first version:

![Plot](https://github.com/BBUK/Bell-Boy/blob/master/images/figure_2.png)

Although the first version produced usable results, for a number of reasons I was not satisfied with it.  There was quite a lot of noise in the output.  There was an compromise between the amount of smoothing that could be applied without the smoothing itself distorting the measurements.  In addition, the angle readings (which were very important to get right so that other inputs into the motion of the bell could be removed from the plot) drifted a little.  A drift of just one degree a minute was enough to completely swamp what needed to be measured.

So I started working on the second version. Based on my experience about the bar-clamp device, I decided to have the second version mount close to the gudgeon pins (the centripetal effects were not as great there).  This meant that the device had to be smaller and, because, I could not find a suitable case that could mount a LiPo battery in AA format, I had to use a "flat" LiPo and using one of those required the device to have built-in charging circuitry.  Here are v1 and v2 devices side by side.

![V1V2](https://github.com/BBUK/Bell-Boy/blob/master/images/v1v2.png)

An advantage of the smaller size was that I could design it to be magnetically mounted.  This makes fixing the Bell-Boy to a bell really easy.  It just clips on and off.  A disadvantage was that the Bell-Boy PCB needed to use surface mount components (including one that is impossible to solder by hand).  I had to build a hot plate for soldering (see PCB assembly page for more details)!

I designed the second version to fit into a commonly available Pi0 case but, alas, there was not enough room to both use the standard version of the Pi0 with the pre-installed header with a LiPo battery of a reasonable size.

Here is a plot from the second version of the device running the updated software.  It is much smoother (although because it was recorded on a much lighter bell than the plot above, you will see that it is much "wavier".  [Explanation to be inserted] 

![Plot](https://github.com/BBUK/Bell-Boy/blob/master/images/figure_3.png)

# How it all works together

In essence the Bell-Boy is a Raspberry Pi Zero connected to an ICM20689 IMU over SPI and some power circuitry.  It has a standard installation of Arch Linux on it and all packages and configuration is undertaken by a single script ([setupBB.sh](https://github.com/BBUK/Bell-Boy/blob/master/setupBB.sh)).  The software comprises a front end and a back end.

### The front end
The first attempt I had to create a front end was .NET based.  This still used raw data pumped from an Arduino over Bluetooth and rejigged it for display.  Because of various problems I had with this version of the front end, with Bluetooth range and because I wanted the front end to be compatible with all types of devices, I decided after about a month to do this the right way and get the front end browser-based.

The best way to achieve this was to use a battery powered Pi attached to the bell to create its own wifi network and serve the web page and data to the device which would use JavaScript to present things to the user in a friendly manner.

HTML5 was a must because canvas elements enable real-time graphics to be displayed.  Data also needed to be pumped to the browser in real-time and for that I would need a technology I had never used before, websockets.

The resulting front end is some pretty simple HTML and a pretty big chunk of Javascript that takes care of pulling data from the device and displaying to the user.

The data that is pulled from the device is either live data (data as the bell is being rung) or a previously recorded sample (downloaded to the device).  The format of the data is as follows:

`A:xxxx.x,R:xxxx.x,C:xxxx.x, D:X, V:XXXXXX # comment`

A= angle, R=angular rate and C=angular acceleration (all in degrees and seconds). The D and V figures are data and values for interesting parts of the swing, so:

D=1 is a detected or manual handstroke chime, the value is the time in seconds since the last chime.<BR>
D=2 is a detected or manual backstroke chime, the value is the time in seconds since the last chime.<BR>
D=3 is a faked handstroke chime, the value is the time in seconds since the last chime.<BR>
D=4 is a faked backstroke chime, the value is the time in seconds since the last chime.<BR>
D=7 is a direction change for the bell, the value is the current method length (in 0.008ms multiples).<BR>
D=8 reports when the bell has hit bottom dead centre, the value is the difference between the expected angle at BDC and the actual angle.<BR>
The first few lines of any file to give some basic details of the systems settings when the file was recorded, the comments explain what is what.

I internally measure angle by having zero degrees as the bell at balance at handstroke and 360 degrees as the bell at balance at backstroke. Thus the entire range of the bell is about -10 to +370 degrees.

### The back end
The Pi on which the back end runs is configured in a reasonably standard hostapd configuration to create its own wifi network.  A webserver/websocket handler serves both static pages and deals with the websockets.

I tried a few different webserver/websocket servers  but settled on websocketd (see [github](https://github.com/joewalnes/websocketd)) as it had a nice interface (communications via stdin and stdout).

The code also take commands from the browser JavaScript so that it knows when to start taking samples or doing anything else such as uploading a previously recorded session.  Have a look at the comments to the code where the various commands and parameters are described.

The Bell-Boy takes and processes samples at a rate of 500 per second.  Nowhere near this level is needed for the user (about 20 samples per second would be enough) BUT such a rate makes it easier to apply corrections to the reported angles of the bell and allows for a fair amount of smoothing to be applied without unduly affecting the responsiveness of the system.  I have settled on a core rate for display purposes of 125Hz.

### Data from the IMUs
I originally used Python for the code to pull data from the IMU.  This worked well but I could not really get above about 50 samples per second.  I wanted to introduce some smoothing to the data without introducing too much delay so that required a higher sample rate.  This resulted in a bit of C code in [grabber.c](https://github.com/BBUK/Bell-Boy/blob/master/grabber/grabber.c).  This pulls data from the IMU, puts it into a Mahony filter to produce a quaternion representing orientation. 

The first version of the Bell-Boy software used a rather clever extended Kalman filter [dcm_imu](https://github.com/hhyyti/dcm-imu) rather than the simpler Mahony filter.   Although dcm_imu was really excellent, I found it difficult to counter a slight drift in the angle measurements.  The bell at times is moving really fast (450 degrees per second) and undergoes two direction reversals and two really big bangs every few seconds so some level of drift is understandable.  The drift was as much as 1 degree a minute whilst the bell was moving - which was simply too much. 

To deal with this drift I needed a better calibrated IMU.  All consumer-grade IMUs have bias errors and scale errors and these errors are different from device to device and change with as the IMU changes temperature.  IMU calibration normally needs specialised equipment (which I didn't have) or is difficult to carry out (very gently turning the device so that each axis points fully towards and fully away from gravity).  For a while, I looked at the BNO080 IMU.  This has internal calibration routines and, although not the easiest device to interface with, produced really good results.  It was not, however, perfect as the device needed to recalibrate itself periodically and if you did not let it do so (eg because your were presently recording a method being rung) then the orientation reported by the device would still drift. The BNO080 was also quite expensive(!).

After some more investigation, I found a method of calibrating IMUs that was quite easy to implement (compared to the alternatives see [notes](https://github.com/BBUK/Bell-Boy/blob/master/utility/NotesOnInstallingimu_tk.txt)) and did not need specialist equipment (see [imu_tk](https://bitbucket.org/alberto_pretto/imu_tk/src/master/)).  This produced really good results and enabled me to move to a cheaper ICM20689 IMU (a more modern replacement to the MPU6050).  The calibration would only have to be undertaken once (i.e. after manufacture of the PCB) so the calibration data could be conveniently stored in the ATmega on the Bell-Boy PCB.   The results were not perfect, however, so I used a feature of how bells are rung to assist.  Between each method, there will always be a minute or so when the bell is at rest, the software detects this and recalibrates itself. 

I thought that the result of the two calibration elements to be really good - drift in any axis at rest is less than 0.3 degrees per hour and accuracy during motion looks to be within 1 degree of truth (this is at the worse case when the bell is rotating at around 450 degrees per second).   

The final main improvement between the first and second versions of the software is that Savitzky-Golay filters are used for smoothing.  These are great as they do not distort the phase of the signal as much as simpler methods and you can do things like differentiation at the same time as smoothing.  Indeed, the core bell acceleration is calculated by applying a second order, first derivative Savitzky-Golay filter to the gyro (angular rate) measurements.  The main disadvantage of using these filters in a real-time environment is that to calculate a value at time "T", you need to have source data between "T+x" and "T-x", where x is half the filter length (rounded down) - so for a filter of length 51, "x" would be 25.  This required samples from the IMU to be buffered before calculations are carried out on them and results in a delay of roughly one tenth of a second between a measurement being taken and it being sent to the user's browser.

### Chime detection
The increased resolution and better smoothing has enabled me to implement a chime detection algorithm.  Whilst anyone who looked at an acceleration plot like the one pictured above can easily see when the bell's acceleration jumps due to a strike, getting a machine to do the same thing accurately and reliably needed some experimentation.  

Without any analysis, I reasoned that some bells may be "bumpier" during normal running than others (eg those on plain bearings rather than roller bearings) so a simple amplitude detection method probably would not work.  The method I chose was to measure the baseline rate of change of acceleration (I don't know the official name for this, it is the derivative of acceleration, let's call it "jolt" for the sake of convenience) when the bell is between chimes (around the 100 to 260 degree mark) and reports a strike when the instantaneous jolt is more than 1.7x the baseline jolt.

The resulting algorithm seems to be perfectly reliable.  Have a look at the dingdong() function in the grabber.c file (although there is additional code in there which does things like fake strikes that are not detected and also puts manual strikes in for usage with tied clappers).  Although I an not absolutely sure that a strike is reported by this system exactly when it is perceived by the ear, because the main thing we are concerned about is the timing between strikes, that timing should nonetheless be accurate(ish).  I estimate that the system will report the timing between strikes within 10ms of what it actually is.

Note one thing, the system takes a little while to settle down when first detecting chimes.  The first two blows might be slightly off.

### Power
The Pi had to be battery powered and the user needed to have a way of switching the device on and off.  Even though power-off SD card corruption seems to be much rarer now than with the first Pi and kernel, I still don't like just removing power from the Pi and would rather have a controlled shutdown followed by a power-off.

The first version of the Bell-Boy device used three ordinary AA sized rechargeable batteries.  The second version needed to be smaller so I used widely available flat LiPo batteries and implemented a charging circuit.  The good thing about the charging design is that the Pi0's micro USB power port could be used to charge the battery.  The charging is supervised by an ATmega328 with an Arduino bootloader installed (it behaves just like an Arduino running at 8Mhz).

Current consumption at idle (device connected to an active browser session but not recording a session) is about 130mA.  Although I have not measured it current consumption when recording will be much higher (perhaps around 200mA).  Current consumption in sleep mode is about 10mA.
