# Bell-Boy construction guide

## Hardware

The hardware comprises:

(a) a Raspberry Pi Zero W (with wifi on board) not the Zero WH (with a header on it). This is widely available from multiple sellers at a cost of around £10.

(b) wifi.  There are two options.  One is just to use the Zero W's internal wifi - this was extensively used in testing but its range was sometimes a bit marginal (its antenna is really close to a large block of metal, the headstock, so this is understandable).  At the time of writing some new firmware was being tested for the Zero W's onboard wifi so the situation may improve.   The preferred option is to use an USB wifi adapter.  There are many of these on the market but not all of them work in Access Point (router) mode in Linux.  The device I have successfully used has a USB ID of 148f:5370 and uses the Ralink RT5370 driver.  Picture below.  Note that: (a) use of a USB wifi adapter requires a USB to microUSB OTG Converter Shim which are very widely available like [this one](https://shop.pimoroni.com/products/usb-to-microusb-otg-converter-shim); (b) that an external antenna means that a slot will need to be cut into the case to fit; and (c) also that calibration (see below) will have to take place without the wifi dongle attached (i.e. using the Pi's onboard wifi).  The software detects what's plugged into it and will always use the wifi plugged into the USB port before the onboard wifi so the onboard wifi is used if nothing is plugged into the Pi's USB port.

![USB WiFi Stick](https://github.com/BBUK/Bell-Boy/blob/master/images/wifistick.png)

(c) an SD card containing a configured Arch Linux install and the Bell Boy software.  It needs to be at least 4GB in size but it is difficult to get ones that small, so any size up to 64GB will be fine - make sure you get one from a seller that sells original cards from known good manufacturers.  Perhaps try the official Raspberry Pi NOOBS card (even though we are not using NOOBS) - cost around £9.

(d) two IMU boards.  The boards I have chosen are are the widely available GY-521 boards containing an MPU6050.  These are often marked ITG/MPU.  Picture is [here](https://playground.arduino.cc/Main/MPU-6050).  Try eBay or anywhere as a source.  Cost around £2.50 each.

(e) the PCB. The Kicad files and gerbers are in the github repository, so you can order your own.  I order from OSH-Park (cheap service for 3 PCBs if you are willing to wait a few weeks).  Cost per PCB is about £10 (incl delivery) but you have to order from OSH Park in multiples of three cards.

(f) a Szomk AK-H-03a case.  This is pretty widely available for a low price (£3 (ish) plus shipping) from a number of sellers on aliexpress.  Here is the main product page http://www.chinaenclosure.com/products/Hot-sale-plastic-handheld-enclosure-with-3AA-batterry-holder-AK-H-03A-industrial-plastic-case-with-1.html but a search for on aliexpress for "3AA enclosure" or "AK-H-03a" should throw up a few listings even if they don't actually mention the manufacturer (Szomk) or the model number.  It comes in orange or light beige versions.  Either will do.  This case was chosen because it is cheap and the PCB is designed to work with this case. It won't be a huge effort to switch to a different case but the PCB would have to be redesigned.  The case comes with the fittings for the battery compartment but does not come with screws to hold the case together or to affix the PCB to the case.  The screws are 6mm M2.6 self tapping for the PCB slots and 8mm M2.2 self tapping for the two case halves. 

(g) a Pimoroni Lipo shim board.  This converts the battery voltage to 5V for the Pi and also provides a low battery signal. The board is designed to work with Lithium Ion or Lithium Polymer batteries but works fine with the NiMH batteries we are using.  Product page is here.  https://shop.pimoroni.com/products/lipo-shim but it is also available from other sellers.  Cost around £10.

(h) some ancillary stuff 3x BAT85 diodes 1x 1N4148 diode a 270R resistor, a 4K7 resistor, a LED, a momentary push to make switch, and some 0.1" headers (2of 2x1 and 1of 2x6) a sticky pad (to act as a spacer between the Pi and the PCB), some stick-on rubber feet and I use a foam strip to stop the batteries rattling around too much in use.  All this is available for a component cost of (guessing) about £0.20 but it is difficult to buy in low quantities.  It is best to buy in bulk and share.

(i) some AA size rechargeable batteries (NiMH ones).  The device has been designed to work with the slightly lower voltage presented by NiMH batteries rather than the non-rechargeable ones so best to use these.  These are widely available but you may like to buy a charger at the same time.  The Energiser ACCU Recharge Pro comes with 4 batteries and is available for £16 or so.  It only charges 2 or 4 batteries, however, (and we are using three).  There are other battery chargers which can charge up to four batteries in any combination and this is probably the way to go (cost of these chargers is about £6-8).

(j) a Micro JST 2.0 PH 2-Pin female connector with flying leads.  This is to connect the Pimoroni LiPo shim to the batteries.  NOTE CAREFULLY these connectors sometimes have red and black leads.  When plugged into the LiPo shim the red lead may go to what the LiPo shim wants as battery -ve and the black lead to battery +ve, accordingly check that whatever lead the LiPo shim expects to be connected to battery -ve (red or black) is connected to battery -ve and whatever the LiPo shim expects as battery +ve to battery +ve.  The LiPo shim has some markings near the connector to help you.

I have made a video to show some parts of the construction process: [here](https://youtu.be/r8ruEEYFfwo).  This video was prepared before I decided on using an USB wifi adapter.

The construction steps are:

### Prepare the case

Put the PCB in the half of the case with the battery compartment so you can see where it fits.  You should be able to see the component markings and just above them you will see spaces for two, two pin headers.  This is where the power button and power LED fit.  With a pencil mark on the case a point directly in line with these headers so you know where to make the holes.  Take out the PCB and put the two halves of the case together (this is just for support for the next step).  You will want to make two holes, one for the LED (3mm) and one for the push switch (5mm). The see the video for the placing of these holes (it is fairly critical).  Note that at this stage it is probably best not to cut the slot for the USB wifi adapter.

Once the holes have been made, affix the battery terminals to the case.  If you are buying your own case you will have a choice of battery terminals, the best ones to use are the ones with the "deep" slot - try the different types, you will then know what I mean.  There may not be a complete set of the "right" double terminals but there should always be enough to do what you want.  The terminals should be configured so that the batteries are in serial configuration, supplying about 3.6V (3x 1.2V) to the LiPo shim.  Glue the terminals to the case, I guess epoxy would be best but all purpose adhesive (not water based) will probably also work.

### Prepare the PCB

I like to glue the IMU boards to the PCB.  It is good to have these as flat as possible to the surface of the board and square with the PCB to minimise errors when it is eventually measuring bells.  

When gluing the IMU to the board you will need to make sure that the holes that you are about to solder are completely in line.  I use a header strip to ensure this (but make sure you don't glue the header strip as well).

Whilst the glue is setting, prepare the Pi.

### Prepare the Pi

The Pimoroni shim connects to the top of the Raspberry Pi and the bottom of the Pi is connected to the PCB.  To arrange this "stack", take the 2x6 header put the long side of the pins from the top of the Pi and through to the bottom so that the black plastic part of the header is on the top of the Pi flush with the board.  This is absolutely not the way this is normally soldered on (normally the short pins go through the Pi).  Solder the header to the Pi, don't use too much solder.  Then solder the Pimoroni shim to the header at the top side of the Pi.  When doing this soldering, it will be useful to solder one pin and then remelt the pin to force the header or the Pimoroni shim (depending on what stage you are at) flat with the board.

### Mount everything up

Once the glue has set on the IMU boards, mount the LED and switch headers.  Again these are not mounted in the usual way, the black plastic part is on the bottom of the board and the pins are then soldered through the top.  See video for details.  

Solder the diodes and resistors in, observing the polarity of the diodes.

Fit the switch to the case and then screw the PCB into the case.  You may need to wiggle the leads from the switch so that they contact the header pins properly.  The switch pins are quite delicate so make sure they are well supported when you are bending them.  Fit the LED and arrange its leads so that they are touching the header pins (observing the polarity of the LED, the cathode (short lead) is nearest the Pi).  Solder the LED and trim its leads.

The reason why the LED and switch are mounted this way is that it is then pretty easy to take the board out.

Affix a sticky pad to the PCB to help support the Pi.  There is no need to expose the "stickyness" on the top of the pad, it is just there for support rather than for sticking the Pi down.  Solder the Pi to the PCB.    Solder the three flying wires from the Pimoroni LiPo Shim to the PCB.

Test fit the USB wifi adapter but placing the OTG shim into the end of the adapter and then plugging it into the Pi.  Mark on the case where the slot needs to be cut and cut the slot (I use a hot wire cutter but other methods are possible).  Both halves of the case will need a slot cut into them.  Screw the PCB into the case and then for security put a cable tie around the USB wifi adapter tighten it and glue it in place (this is to stop the USB wifi adapter being pulled out).  See image below.  Let the glue set.

Stick the foam strip to the back of the battery cover, it will be difficult to slide the battery cover on the first time (with batteries in) but it will soon mould to the right shape.  Also stick the rubber feet to the case (the side that does not have the battery cover on it).  Try to be accurate with these feet, their positioning has a big effect how level and so so accurate the device is in use (and see the levelling section below).

Finally, test fit the PH connector to the Pimoroni shim, check which colour lead goes is +ve and which is -ve and solder the leads to the battery connector tabs.  Make sure that the power leads don't snag against the SD card (push them to one side of the SD card).

This is what it should look like:

![Internals](https://github.com/BBUK/Bell-Boy/blob/master/images/Internals.png)

## Testing

Put the SD card (after programming - see below) into the Pi (the PCB will need to be out of the case to do this) and push and hold the power button down for around six seconds the LED should glow brightly, then release the button.   The device is now on.

To switch it off, you can do so by either using the web console or by pushing the power button for about five seconds (minimum) or until it goes off completely (about 10-15 seconds).  Then release the button.

## Preparing the SD card

This section just covers the basics of the Bell-Boy software installation.  The code is open source and can be freely downloaded but the icons used by the browser interface, whilst free to be included in a website or a product, are licensed from a professional designer so can not be supplied directly.  There is a password protected file on this github that contains the images and I can let anyone who wants to use the software have the password. If you buy the pack from me (see below) the programmed SD card I will supply will have these icons on it. 

The software that runs the Bell-Boy is installed in a Linux environment - one particular Linux distribution called Arch Linux is used.

The first step is to install Arch Linux onto the SD card.  Follow the instructions [here](https://archlinuxarm.org/platforms/armv6/raspberry-pi) (click on the "Installation" tab)

Once that is complete then the next stage of configuration happens on the Pi itself.  You will need to have access to the command line of the Pi and the best way to do that is to use a USB ethernet connector and to connect to it over SSH.  The PCB is designed so that you can attach the USB ethernet device to the Pi even after the PCB has been assembled.  The initial username:password combination is alarm:alarm.  Then enter the following commands

    su root (type "root" as the password)
    cd ~
    wget https://github.com/BBUK/Bell-Boy/raw/master/setupBB.sh
    chmod a+x setupBB.sh
    ./setupBB.sh

You will see lots of text going up the screen whilst everything is being installed and configured.  The last step will be to install the icons and you will be asked to provide the password.  If you don't have the password just press enter (no icons will be installed).  The Pi will then automatically shut down if everything is OK.

## Packs of parts

I am going to make packs of the parts available for purchase. These packs will include everything needed to make your own Bell-Boy device apart from the Raspberry Pi (because sellers limit sales to one per person).

I have yet to decide the purchase route - perhaps look at BellBoard.

## Levelling

This stage is optional.  Once the rubber feet are stuck onto the bottom of the case (I treat the top as the case as the one with the battery cover on it), the result might not be completely level for all sorts of reasons such as the size of the feet, warping of the case etc.  Find a very level surface and put the Bell-Boy onto the surface (feet down).  Push each of the corners of the device from the top and see if there is any wobbling.  If there is any pack under the offending foot with tape (I use clear duct tape, it is about 180 microns thick so ideal for this).  Don't worry about cutting the tape so that it fits neatly on the foot just yet, just rip a section off and stick it on the foot.

Once the device is level trim the tape you have stuck onto each foot with a pair of scissors.  If you angle the scissors to the angle of the side of the foot, it is really easy to get a neat (i.e. almost invisible) result.

## Calibration

This stage is optional.  There is an executable in the /srv/http/ folder called MPU6050_calibrate and that automates the process (mostly).  The calibration is worth doing because the accelerometers on the IMU boards need to have corrections for both offset and gain.  It works by putting the device in four different orientations and taking measurements.  The Bell-Boy device should be fully assembled with the case fully screwed together and without any external wifi antenna.

First prepare a very flat surface (you will need a bullseye spirit level or something similar).  The completed Bell-Boy device should be placed on the surface with one of the large flat sides down.  Switch it on, connect to its wifi network and start a SSH session.  Start the MPU6050_calibrate program (over SSH), it will run through an initial stage around gyro biasses (the gyros are not calibrated now, but they are used to work out how still the device is and hence the accuracy of the likely accelerometer measurements).  The program will complain about being insufficiently still (a lot) as it is (intentionally really sensitive to shaking and slight movements).  Once you see something like "East Read" (or another point of the compass), turn the Bell-Boy so that it is resting on one of the long edges - after a few seconds of complaint a reading should be taken and then another turn (by you) to the other flat face and then once a reading has been taken to the other long edge.  Here is a pic illustrating the four orientations:

![Calibration Orientations](https://github.com/BBUK/Bell-Boy/blob/master/images/Calibrate.png)

After all four orientations have been read, the program will print out some text with numbers on it and that's it.  You can then shut the machine down using:
`sync && shutdown -h now`

One calibration is complete, you can plug in the USB wifi adapter and your device is now finished.

### Licence
Licensed under the TAPR Open Hardware License (www.tapr.org/OHL)