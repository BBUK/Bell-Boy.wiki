
This page talks about making the PCB for the Bell-Boy (the board that pushes onto the Raspberry Pi).  Assembly of the Bell-Boy device itself (i.e. soldering on a header onto the Raspberry Pi and fitting everything into the case) is the subject of the other assembly page.  Whilst the device is still in its testing phase, I will be making quite a few Bell-Boy PCBs available for this final assembly.

The overall idea for the Bell-Boy was that it could have been made by anyone with basic soldering skills.  That was indeed true for version 1 of the Bell-Boy.  Version 2 of the Bell-Boy is much smaller, uses surface mount components and, importantly the IMU chip is a 0.4mm LGA package IC which is not possible to solder using a hand-held soldering iron. 

As a result, anyone that wants to made a Bell-Boy PCB will need rather advanced soldering skills.  If, however, someone produces a breakout for the IMU chip concerned, the ICM20689 (and is a reliable source of supply) I can redesign the PCB to use this breakout instead - and everything will then be capable of being hand soldered.

Whilst I did consider manufacturing and selling completed Bell-Boy PCBs myself, I am reasonably sure that I will not fit into the subassembly exemption for CE marking of electronic devices.  There is only one use for the completed PCB and so it will be treated as part for a single product rather than a subassembly for more general use.  Whilst I could CE mark the Bell-Boy, there could be quite some cost involved (especially as it is a Wifi transmitter.  This is not my expert field so please let me know if you know better.

Ultimately I am caught between the proverbial rock and hard place.  The PCBs are difficult to solder up as they are (i.e. unless and until a breakout appears).  I am happy to make them, but can not lawfully do so unless I CE mark the Bell-Boy device as a whole.  I can't afford that!

Nonetheless, this page will give anyone enough information to make their own Bell-Boy PCB.

###Gerbers and the PCB board
The gerbers for the PCB manufacture are in the kicad/gerbers folder in this respository and there is a handy zip file with all the necessary files already zipped up to drop to your favourite PCB manufacturer. I have used [OSH Park](https://oshpark.com/) and [PCBWay](https://www.pcbway.com/) without problem.  Just register and drop the zip file into the site.  

One thing to note, however, is that the pads for the header on the board go slightly outside the board outline.  This may trigger a warning from the PCB manufacturer.  If you get this warning, it is fine to tell them to manufacture as is.  By way of explanation for this apparent error, I looked at a few cases for the Bell-Boy and one I considered had rather tight clearances.

If you don't already have one, you will also need a solder stencil for the PCB (see later) it is best to order this at the time of your PCB order (if using PCBWay).  Otherwise there are loads of manufacturers (eg [OSH Stencils](https://www.oshstencils.com/)).  Don't order the stencil with a frame, that's for use with a specialist solder spreader.

###BOM
Here is the BOM for the Bell-Boy PCB.  Sorry about the non-sequential component numbering:

| Component name | Component type and package              |
| -------------- | --------------------------------------- |
| Content Cell   | Content Cell                            |
| Content Cell   | Content Cell                            | 

###Soldering
Although some of the components of the PCB are difficult to solder by hand, the 0.4mm LGA for the ICM20689 is impossible (I dare anyone to prove me wrong).  The only realistic way of soldering this component at home is using a hot plate or a reflow oven.  I didn't have either so I made this rather ghetto hot plate.

![Hot Plate](https://github.com/BBUK/Bell-Boy/blob/master/images/hotplate.png)

What you are looking at is an unregulated hot plate available from Aliexpress for less than 10 dollars, a thermistor (under the hot plate) to measure temperature, an Arduino which has PID controller and LCD software installed and a zero crossing solid state relay.  All this is affixed to some leftover flooring.  The result is a regulated temperature hot plate that can do a full JEDEC soldering cycle (leaded or lead free) with a press of a button.