# Install OS

Follow the official OS image installation guide from [raspberrypi.org](https://www.raspberrypi.org/documentation/installation/installing-images/) to install Raspian on your Pi.
Occasionally, the installer may complain file system errors during OS installation. A quick way to get rid of those errors is to try a different MicroSD card.

# Controlling the Huawei Dongle

**Understanding the Modes:** 

The Huawei Dongle / modem offers multiple modes:
* **CD / Storage mode:** Dongle acts as a USB storage.
* **Serial / Modem Only mode:** Dongle acts as a Serial modem and supports AT commands. Celluar Internet connectivity is NOT available by default in this mode. 
* **Web / Hilink mode:** Dongle provides Cellular Internet connectivity by default. However, AT commands will not be supported. 

One has to find out from the Dongle manufacturer's website on what are the mode IDs for the respective modem.  
For the Huawei dongle used here, the mode IDs are:
* **CD Mode: ID 12d1:1f01**
* **Web / HiLink Mode: ID 12d1:14dc**
* **Serial Mode: ID 12d1:1442**

By default, on Linux Systems the Dongle will be in Web or Hilink mode. Plug the device in a USB port on Pi and open the terminal and fire lsusb command. 
For instance, see the highlighting in the below image. The Dongle is detected in Web/ Hilink mode. 
[[images/image2017-3-14_19-24-41.png]]

**Why Mode Switching is required:** 

For SMS shoulder tap to work, it is desired that the Client Side code (means the code on PI) can control the Huawei Dongle modes and switch between Hilink and Serial modes. 
This is because, when the Device wants to be in Online State to exchange data, it will need Internet connectivity so the Dongle needs to be in Hilink mode, whereas when the Device wants to go in Sleep State it needs to be able to read SMS and therefore needs the Dongle to be in Serial mode. 

**How to do Mode Switching:**
If the Dongle is not detected in Modem mode then do following:
1. sudo apt-get upgrade
2. sudo apt-get update
3. sudo apt-get install libusb-1.0-0-dev
4. Install usbmodeswitch and usbmodeswitch_data from [here](http://www.draisberghof.de/usb_modeswitch/ ). 

The mode-swtich comes into effect either on reboot or on Hot-swapping, i.e. take the dongle out and then insert it again in the usb port. 

In Serial Mode, the modem will show the appropriate ID, i.e. 12d1:1442 as well as it will create an interface to talk to the modem, i.e. /dev/ttyUSB0

Toggle the settings in /etc/usb_modeswitch.d/12d1:1f01 and then verify that the mode is switched. 

[[images/image2017-3-14_21-33-0.png]]

As can be seen in the above image the Device changed mode from Hilink (14dc) to Serial (1442). 

