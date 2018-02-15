First of all note that I have gone into quite some detail on this page, I have done so primarily to be as clear as I can be on the Bell-Boy device's functionality (and its limitations) - if anyone wants (or wants to write) a quick start page then let me know (or submit a PR).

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