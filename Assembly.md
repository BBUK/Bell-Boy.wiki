# Bell-Boy construction guide

## Hardware

The hardware comprises:

(a) a Raspberry Pi Zero but not the version with the pin header installed.  You can use the wifi or non-wifi version of the Pi zero but probably best to use the non-wifi version.  Cost around £5.

(b) wifi.  There are two options.  One is just to use the wifi version of the Pi Zero and use its internal wifi - this was extensively used in testing but its range was sometimes a bit marginal (its antenna is really close to a large block of metal, the headstock, so this is understandable).  The preferred option is to use an USB wifi adapter.  There are many of these on the market but not all of them work in Access Point (router) mode in Linux.  The wifi adapters I have had most success with use the Ralink RT5370 driver.  Note that use of a USB wifi adapter requires a USB to microUSB OTG Converter Shim which are very widely available like [this one](https://shop.pimoroni.com/products/usb-to-microusb-otg-converter-shim).  The software detects what's plugged into it and will always use the wifi plugged into the USB port before the onboard wifi so the onboard wifi is used if nothing is plugged into the Pi's USB port.  Total cost around £10.

![USB WiFi Stick](https://github.com/BBUK/Bell-Boy/blob/master/images/wifistick.png)

(c) an SD card containing a configured Arch Linux install and the Bell Boy software.  It needs to be at least 4GB in size but it is difficult to get ones that small, so any size up to 64GB will be fine - make sure you get one from a seller that sells original cards from known good manufacturers.  Perhaps try the official Raspberry Pi NOOBS card (even though we are not using NOOBS) - cost around £9.

(d) the PCB. I have the bare boards manufactured by OSH-Park and PCBWay. The Kicad files and gerbers are in the github repository so you can make these too if you like.  This second version of the Bell-Boy is much smaller than the first and uses some really tiny surface mount components.  Soldering the bare boards up is, therefore, quite difficult to do (I had to make my own reflow plate!).  The good news is that I will be making assembled and calibrated boards available as part of a kit.  

(e) a case.  These are pretty widely available for a low price (£3 (ish) plus shipping) from a number of sellers on eBay and AliExpress. 

(f) a LiPo rechargeable battery.  The device has been designed to work with two sizes of battery 803040 (8mm thick, 30mm wide and 40mm long) and 703040 (7mm thick, 30mm wide and 40mm long).  A 603048 battery just fits but is not recommended. 
Although these batteries are really common, they do have their dangers and they can cause a fire or explode is mistreated. 
 If you are to assemble your own Bell-Boy you will have to satisfy yourself that you are competent to handle them.  See [here](http://thedronegirl.com/2015/02/07/lipo-battery/) for some sage warnings.  The most important thing is not to crush, bend or puncture them and to never use them if they are puffed.  The Bell-Boy will deal with charging the battery (it has a charging circuit built in).  The peak charge current is around 250mA so ensure that your battery can cope with that (most batteries above 250mAh capacity will).  Battery cost around £6.  Bear in mind that capacity overstatement is rife amongst many LiPo battery sellers.  Just because something is marked 900mAh, don't expect that to be the case.

The kit includes everything you need apart from the Raspberry Pi and a LiPo battery. 

If you are buying the kit, the construction steps are:

### Solder a header onto the Raspberry Pi

To allow the right level of space above the Bell-Boy PCB so that a battery can be fitted, we want the Bell-Boy PCB to be pretty much exactly 5mm from the Raspberry Pi board.  This requires putting your own pin header on the Raspberry Pi.  You can just solder it on if you like but that method is error-prone because if the header is slightly misaligned the Bell-Boy PCB might not fit or the resulting PCB stack might not fit into the case.

The better way is to mount the header onto the Raspberry Pi, push the Bell-Boy PCB onto the Pi, use the spacers to ensure that the boards are properly separated and aligned and then solder the header onto the Raspberry Pi.

Note that the header supplied is 2x16 but that the Raspberry Pi fits 2x20 header.  I needed the extra space to fit a push button.  The eight unused spots are on the side of the Raspberry Pi furthest away from the SD card.  

### Solder the LiPo battery

Be really careful with these. I would only ever use one that has a protection circuit built in.  When soldering it to the Bell-Boy PCB solder one wire at a time and keep the free wire insulated (eg a bit of tape at the end) until you are realy to solder it in.  Affix the board to the Bell-Boy PCB using double-sided tape.  If there is enough space above the battery and the case put a foam spacer in (but don't crush the battery).

When fitting the battery, ensure that the screw holes in the corner of the board are free.

### Assemble it up

If you unmounted the Bell-Boy PCB to solder the battery, remount it onto the Raspberry Pi.  Put the spacers between the two boards and the screws from the top of the Bell-Boy PCB.  Screw the stack into the case bottom and then click on the case top (ensuring the LED pops through the hole in the top of the case as you are so doing.)

This is what it should look like:

![Internals](https://github.com/BBUK/Bell-Boy/blob/master/images/Internals.png)

## Testing

Put the SD card (after programming - see below) into the Pi and push and hold the power button down for around two seconds until the LED lights red, then release the button.   The device is now on.  If everything is working, the LED should flash a slow red only for about 5-6 seconds before starting a slow green flash.  The green flashing indicates that the Pi is booting and getting the Bell-Boy software ready.

After about a minute, the green flash should become intermittent.  This means that the Pi has successfully booted and its wifi network is up. 

To switch it off, you can do so by either using the web console or by pushing the power button for about two seconds.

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

## Calibration

The accelerometers on the IMU boards need to have corrections for both offset and gain.  These corrections differ from device to device.  Because we are looking to get really good accuracy from the Bell-Boy, we need to calibrate the Bell-Boy after assembling the PCB.

Calibrating IMUs is a bit more difficult than it sounds as normally you have to put the device into different positions (very accurately).  Professionals use mechanical equipment to do this positioning but I don't have any. [This](https://bitbucket.org/alberto_pretto/imu_tk) method, however, uses some really clever mathematics that I don't remotely understand to calibrate IMUs using a series of random positions.  The code to do the calibration is available in this repository (along with build instructions both for imu_tk and ceres-solver on which it depends).  I don't really recommend anyone trying this themselves as compiling the code and running it is a bit involved.  It will be better to get the kit from me which has already been calibrated.

Note that the calibration it actually stored in a chip on the Bell-Boy PCB, so you won't lose the calibration if you replace the SD card. 

### Licence
Licensed under the TAPR Open Hardware License (www.tapr.org/OHL)