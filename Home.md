# Welcome to the Bell-Boy wiki!
Here you can find out how to [assemble](https://github.com/BBUK/Bell-Boy/wiki/Assembly) the Bell-Boy device, what to [do first](https://github.com/BBUK/Bell-Boy/wiki/First%20use%20and%20familiarisation) once you have assembled it and how to [use](https://github.com/BBUK/Bell-Boy/wiki/User-guide) it.
![Some Bell-Boys](https://github.com/BBUK/Bell-Boy/blob/master/images/BBstack.png)

# How does it all work?
Like many pieces of technology, it is absolutely not necessary to understand completely how it works in order to use all of its functionality.  That said, some explanation will help ensure you get the best from your device.  First some terminology:

* Bell-Boy device - this is the device you have constructed or which has been constructed for you.  The samples ones I have created are in orange boxes.  In normal use it will be affixed to the top of the headstock (when the bell is down).  Most headstocks I have seen have flat tops (parallel with the ground) when the bell is down BUT I have seen some that have a curved top which will make mounting more difficult.  There are two possible alternative mounting positions: (a) the side of the headstock; and (b) on the wheel - if there is sufficient demand, I will write the code for these two alternative mounting positions such that they are automatically detected
* IMU - this are the two small boards on the Bell-Boy device's PCB.  They each have three electronic gyroscopes (each measuring rotational velocities in one of the three axes) and three accelerometers (measuring acceleration - again one for each of the three axes).  The IMU used in the first version of the Bell-Boy device uses a very popular and widely available IMU device (based on a MPU6050) which has multiple sources of supply. 
* Raspberry Pi - this is the computing device that is at the heart of the Bell-Boy.  It reads samples from the IMU, puts them through a mathematical process to obtain the angle of the bell, the rate at which it is rotating and accelerating and makes these available to a webserver also running on the Pi.  The server pushes data to the user's browser that does some further processing and then displays the result on the screen.

The most important thing to appreciate first is that the IMU does not measure rope pull strength.  All it can measure is the rate at which the bell is rotating and the acceleration that the bell is experiencing.  This means that stronger pulls on heavier bells may register as being the same as weaker pulls on lighter bells.  This has the disadvantage that there is no absolute measure of pull strength(*) but has the advantage of easier comparisons of bell handling techniques between bells of different weights.

(*) Actually, absolute pull strength could be directly calculated but that would require some quite detailed measurements of the bell system.  

The raw measurements taken by the IMU are used to estimate the position (angle) of the bell.  This estimation uses a mathematical algorithm originally developed as part of the space programme and works out to be pretty accurate.  I have, however tried to improve its accuracy as the bell's motion is much more constrained than that of a spaceship which allows certain assumptions of bell position to be made.

The measurements also have a large gravity component that has to be removed to show something that is more analogous to rope pull strength.  To give you an idea of what we are dealing with, see this image:

![Gravity and bells](https://github.com/BBUK/Bell-Boy/blob/master/images/figure_2.png)

This image shows a few strokes of the bell overlayed on each other.  The angle of the bell is on the X axis (handstroke and backstroke are both plotted but you can't see the difference here because they are on top of each other).  The Y axis is the rotational acceleration of the bell (which has had a small amount of smoothing applied).  The red plot is the raw reading showing all acceleration. You will see that it is mostly a sine wave which is what you would expect for gravitational pull on a rotating system.  The big spike at the extreme left of the plot is a stay bounce.  Ignoring the stay bounce, the blue plot shows the result after the effect of gravity has been removed.  It is mostly flat apart from two large and two small spikes (which are strike related) and the far left and right of the plot which shows an accelerative effect at start of handstroke (left and above the axis) and at start of backstroke (right and below the axis). These small humps are what is of interest here as they are primarily caused by the pull on the rope.

(Aside from gravity, there are other effects such as that of the clapper (whilst joined with one face of the bell and when striking), vibration, stay bounces and, yes, even the weight of the rope.  Some of these are large effects and perfectly readable but they are dwarfed by the gravitational effect.  The main improvement I would like to make to the overall Bell-Boy system is to calibrate out not only gravity but also how the clapper affects the motion of the bell when joined with the inner face of the bell.)

If you are interested in the technicalities behind this project, first of all may I applaud your inner geek and then may I refer you to the [technicals](https://github.com/BBUK/Bell-Boy/wiki/Technicals) page.  I will welcome any comments for improvement (best on the issues page of this project) and would especially welcome PRs which I will review as soon as I can.

### Browser types
The Bell-Boy device is not that sophisticated but it uses two technologies in its communications with your browser, websockets and Javascript.  You need not know what these are but the Bell-Boy device will not work with browsers that have not been updated since (about) 2012 or which do not support Javascript.  The Bell-Boy device is best operated via a browser running on a computer or a laptop.  It will work with many tablets but the browsers on tablets are sometimes designed to resize or zoom the page in a way that the software does not understand, so the display may not be as neat as that on a laptop.  The Bell-Boy device will also work on mobile phones but many of the browsers on phones have Javascript disabled and you will need to go into the settings on your phone to enable Javascript.

### A little word on security.
The Bell-Boy device is not designed to be secure, it is designed to be accessible and easy to use.  Anyone within range of its wifi network will be able to connect to it (it creates an open, unsecured wifi network).  If there is demand, I could pretty easily insert password protection both for the wifi network (and also for the windows file share (see later).  One one file needs to be changed. 

Have fun

BBUK