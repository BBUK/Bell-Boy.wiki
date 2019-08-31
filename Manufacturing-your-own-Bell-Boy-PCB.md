
This page talks about making the PCB for the Bell-Boy (the board that pushes onto the Raspberry Pi).  Assembly of the Bell-Boy device itself (i.e. soldering on a header onto the Raspberry Pi and fitting everything into the case) is the subject of the Assembly page.  Whilst the device is still in its testing phase, I will be making quite a few Bell-Boy PCBs available for this final assembly.

![PCBs](https://github.com/BBUK/Bell-Boy/blob/master/images/PCB2.png)

The overall idea for the Bell-Boy was that it could have been made by anyone with basic soldering skills.  That was indeed true for version 1 of the Bell-Boy.  Version 2 of the Bell-Boy is much smaller, uses surface mount components and, importantly the IMU chip is a 0.5mm QFN package IC which is not possible to solder using a hand-held soldering iron. 

As a result, anyone that wants to made a Bell-Boy PCB will need rather advanced soldering skills.  If, however, someone produces a breakout for the IMU chip concerned, the ICM20689 (and is a reliable source of supply) I can redesign the PCB to use this breakout instead - and everything will then be capable of being hand soldered.

Whilst I did consider manufacturing and selling completed Bell-Boy PCBs myself, I am reasonably sure that I will not fit into the subassembly exemption for CE marking of electronic devices.  There is only one use for the completed PCB and so it will be treated as part for a single product rather than a subassembly for more general use.  Whilst I could CE mark the Bell-Boy, there could be quite some cost involved (especially as it is a Wifi transmitter).  This is not my expert field so please let me know if you know better.

Ultimately I am caught between the proverbial rock and hard place.  The PCBs are difficult to solder up as they are (i.e. unless and until a breakout appears).  I am happy to make them, but can not lawfully do so unless I CE mark the Bell-Boy device as a whole.  I can't afford that!

Nonetheless, this page will give anyone enough information to make their own Bell-Boy PCB.  Note that this page gives instructions to make the PCB, solder the surface mount components and to calibrate the IMU.  The through-hole components are best installed as described on the [Assembly](https://github.com/BBUK/Bell-Boy/wiki/Assembly) page - this is because it is easier to solder on a header to the Pi0 if there are no through-hole components in the way. 

### Gerbers and the PCB board
The gerbers for the PCB manufacture are in the kicad/gerbers folder in this respository and there is a handy zip file with all the necessary files already zipped up to drop to your favourite PCB manufacturer. I have used [OSH Park](https://oshpark.com/) and [PCBWay](https://www.pcbway.com/) without problem.  Just register and drop the zip file into the site.  

One thing to note, however, is that the pads for the header on the board go slightly outside the board outline.  This may trigger a warning from the PCB manufacturer.  If you get this warning, it is fine to tell them to manufacture as is.  By way of explanation for this apparent error, I looked at a few cases for the Bell-Boy and one I considered had rather tight clearances.

If you don't already have one, you will also need a solder stencil for the PCB (see later) it is best to order this at the time of your PCB order (if using PCBWay).  Otherwise there are loads of manufacturers (eg [OSH Stencils](https://www.oshstencils.com/)).  Don't order the stencil with a frame, that's for use with a specialist solder spreader.

### BOM
Here is the BOM for the Bell-Boy PCB.  Sorry about the non-sequential component numbering:

| Component name | Component type and package                                |
| -------------- | --------------------------------------------------------- |
|      U1        | ATmega328P-AU - Package_QFP:LQFP-32_7x7mm_P0.8mm          |
|      U2        | MAX40200 - Package_TO_SOT_SMD:SOT-23-5                    | 
|      U3        | MCP73831-2-OT - Package_TO_SOT_SMD:SOT-23-5               | 
|      U4        | MAX40200 - Package_TO_SOT_SMD:SOT-23-5                    |
|      U5        | ICM-20689 Sensor_Motion:InvenSense_QFN-24_4x4mm_P0.5mm    |
|      D1        | BAT54C - Package_TO_SOT_SMD:SOT-23                        |
|      R1        | 82R - PackageSMD:R_1206_3216_Metric                       | 
|      R2        | 10K - PackageSMD:R_1206_3216_Metric                       | 
|      R3        | 4K7 - PackageSMD:R_1206_3216_Metric                       | 
|      R4        | 10K - PackageSMD:R_1206_3216_Metric                       | 
|      R5        | 10K - PackageSMD:R_1206_3216_Metric                       | 
|      R6        | 10K - PackageSMD:R_1206_3216_Metric                       | 
|      R7        | 100K - PackageSMD:R_1206_3216_Metric                      | 
|      R8        | 10K - PackageSMD:R_1206_3216_Metric                       | 
|      C1        | 100n - PackageSMD:R_1206_3216_Metric                      | 
|      C2        | 100n - PackageSMD:R_1206_3216_Metric                      | 
|      C3        | 100n - PackageSMD:R_1206_3216_Metric                      | 
|      C4        | 4u7 - PackageSMD:R_1206_3216_Metric                       | 
|      C5        | 4u7 - PackageSMD:R_1206_3216_Metric                       | 
|      C6        | 4u7 - PackageSMD:R_1206_3216_Metric                       | 
|      C7        | 10n - PackageSMD:R_1206_3216_Metric                       | 
|      C9        | 470n - PackageSMD:R_1206_3216_Metric                      | 
|      C10       | 100n - PackageSMD:R_1206_3216_Metric                      | 
|      C14       | 2u2 - PackageSMD:R_1206_3216_Metric                       | 
|      J4        | Conn_02x16_Odd_Even PinSocket_2.54mm:_Vertical_SMD        | 
|      SW1       | Button_Switch_THT:SW_Tactile_SPST_Angled_PTS645Vx39-2LFS  |
|      LED1      | 2 pin red/green 3mm                                       | 

### Soldering
Although some of the components of the PCB are difficult to solder by hand, the 0.5mm QFN for the ICM20689 is impossible (I dare anyone to prove me wrong).  The only realistic way of soldering this component at home is using a hot plate or a reflow oven.  I didn't have either so I made this rather ghetto-looking hot plate.

![Hot Plate](https://github.com/BBUK/Bell-Boy/blob/master/images/hotplate.png)

What you are looking at is an unregulated hot plate available from Aliexpress for less than 10 dollars, a thermistor (under the hot plate) to measure temperature, an Arduino which has PID controller and LCD software installed and a zero crossing solid state relay.  All this is affixed to some leftover flooring.  The result is a regulated temperature hot plate that can do a full JEDEC soldering cycle (leaded or lead free) with a press of a button.

Everyone has their own preferred process for surface mount soldering.  Don't let me dissuade you from yours but I have a particular two stage soldering process that I find works reliably with this PCB.  I use the stencil to spread solder paste onto the PCB in the usual way.  I then place all components other than the ATmega, the ICM20689 and the 2x16 header onto the board.  Remember that the through-hole LED and switch (on the other side of the board) are placed later (in separate process to the one described on this page). I then put the result onto the hot plate and take it through the standard JEDEC soldering cycle.

After the cycle is complete, I inspect the board for any problems.  Some components may not have soldered properly or were improperly positioned (the smaller SOT-23-5 or -3 devices perhaps), these can be fixed in the next stage but to make it easier, squirt a bit of quality flux over any relevant component's pads.

There may also be solder shorts on the pads for the ATmega or for the ICM20689.  These shorts should be fixed now with a hand-held soldering iron.  Remember that if you are using a lead-free process you will need to be lead-free throughout (and vice versa).  I have a hand soldering iron that is always just used for lead-free assemblies.  When fixing the shorts, you must be careful not to take the solder from the pads, just correct the short, there *must* be enough solder to actually solder the component.  Take your time here, it is the most fiddly part of the task.

Once you have fixed any shorts, place flux on the pads for the ATmega, the ICM20689 and the 2x16 header.  For the ATmega and the ICM20689, you might find it easier to also put some flux on the board at the centre of where the component will go.  The stickiness of the flux will help stop the component slipping.

You can then place the ATmega and the ICM20689.  There is a little circle on the board denoting pin 1.  Strangely the ATmega is harder to place than the IMU, this is because the IC slips off the pads pretty easily.  Place it and the ICM20689 accurately, for the latter you should be able to see an even amount of pad protruding on each of the four sides of the IC.  Use the finest tweezers for this task.

Place the 2x16 header now.

Put the PCB on the hot plate and take it through its cycle.  When the solder first melts, that is the time to correct any misplaced components from the first stage solder.  Once the board has reached full temperature, move the ICM20689 into position (it may have slid around a bit) and once it is, give it a tap.  This will help make the joints underneath the IC.  Don't hit the thing hard so that it moves away from its pads just about the tiniest little rap on the top of the chip you can manage with your tweezers.  The IC may move slightly but should come back into position (because of the surface tension of the molten solder).

Once the cycle is complete and the board has cooled. Inspect the board.  The ICM20689 should be centred on its pads.  Next just gently run a fine-tipped hot soldering iron on each of the four edges of the ICM20689.  The idea is to just reflow the solder (whilst there is still flux around) to ensure that the IC is soldered correctly.  Just a second of heat per side should be enough and you should feel the iron bump a little on the pads.

Clean off the flux residues and do a final inspection. 

### Programming the ATmega
The hard bit is over.  You now need to program the Arduino bootloader onto the ATmega.  I used [these](https://www.arduino.cc/en/Tutorial/ArduinoToBreadboard) instructions - the Minimal Circuit (Eliminating the External Clock) section and just the part about loading the bootloader.  Here is what I use to program the bootloader.

![Bootloading](https://github.com/BBUK/Bell-Boy/blob/master/images/Bootloading.png)

Once the bootloader is programmed, the Bell-Boy sketch needs to be installed.  This installation uses a standard FTDI header.  The device to be programmed is the "ATmega328 on a breadboard (8 MHz internal clock)" The sketch is in the arduino/bellboy folder.  Here is a photo showing the sketch being uploaded.

![Programming](https://github.com/BBUK/Bell-Boy/blob/master/images/Programming.png)

Don't try to program the ATmega with a battery installed or with the PCB mounted on a Pi - there is potential for a power rail conflict as the ATmega is powered from the FTDI header!

### Calibrating the ICM20689

The sensors on the IMU boards need to have corrections for both offset and gain.  These corrections differ from device to device.  Because we are looking to get really good accuracy from the Bell-Boy, we need to calibrate the Bell-Boy after assembling the PCB.

Calibrating IMUs is a bit more difficult than it sounds as normally you have to put the device into different positions (very accurately).  Professionals use mechanical equipment to do this positioning but I don't have any. [This](https://bitbucket.org/alberto_pretto/imu_tk) method, however, uses some really clever mathematics that I don't remotely understand to calibrate IMUs by placing them series of different positions.  The way to run the code to do the calibration is available [here](https://github.com/BBUK/Bell-Boy/blob/master/utility/NotesOnInstallingimu_tk.txt) (along with build instructions both for imu_tk and ceres-solver on which it depends).  Ceres-solver only *just* compiles on the Raspberry Pi zero.  You can compile more easily on a faster Raspberry Pi or one with more memory but if you want to do the actual calibration itself on one of these Pis, you *MUST* not try to power these larger Pis with the Bell-Boy PCB - it has not been designed for this - you should use an external power supply (i.e. powering the Pi in the normal way).  You can still place the Bell-Boy PCB on the Pi's header but remove the battery first (there is no need to push the power button on the Bell-Boy PCB when powering the Pi externally).

Note that when connected to the Pi: (a) be careful that the last 4 pins on each row of the Pi's header do not short against the switch on the Bell-Boy PCB; and (b) the Bell-Boy LED will probably keep doing a slow green flash (this is OK, just ignore it). 

To make the calibration process a bit easier, I made this up which is a battery powered Pi3A mounted on an adjustable tripod.
 
![Calibration](https://github.com/BBUK/Bell-Boy/blob/master/images/CalibrationDevice.png)

There is an alternative method of calibration that is easier to implement and produces pretty much indistinguishable results from the fuller calibration offered by the method described above.  It can also be easily run on the completed Bell-Boy itself (even under the power of its own battery).  

To use this method you should first install the normal Bell-Boy software on the SD card (see Assembly page) and have enough battery charge (half full is more than enough).  Power the device on and wait for it to boot.  Connect to the Bell-Boy's wifi network and SSH into the Bell-Boy as root (its IP address is 10.0.0.1, username root, password root).  In the shell, compile calibrate-6.c (it will be in the Bell-Boy/utility directory ("gcc calibrate-6.c -o calibrate -lm -lbcm2835").  For the next step, you should NOT have an active Bell-Boy browser window open and you should stop the power monitor service (systemctl stop powermonitor).  Run the calibrate executable (./calibrate).  Enter SAMP: a few times until the reported sample period is stable (give it a minute or two to warm up) and then enter CALI:.  Then just follow the on-screen instructions.  In short, the Bell-Boy needs to be kept stable for about half a minute and it is then moved to rest on each of its six faces (it does not have to be perfectly square on each face).  The on-screen instructions will tell you when to move from face to face and which faces are left.  When you see "Calibration complete!" enter SAVE: to save the calibration data to the Bell-Boy PCB (you will see some messages which are really just a sanity check allowing you to cancel the save if you see strange data).  

Once the calibration data has been saved and properly verified (see on-screen), press CTRL-C to exit the calibrate executable and power off the Bell-Boy (the Bell-Boy's power button will not work properly because the power monitor service has been stopped so you can just enter a "sync && poweroff" in the shell).