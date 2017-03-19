Welcome to the sms-shoulder-tap wiki!

# Problem Statement
**How to wake up a sleeping IOT Device and bring the Device Online?**

An **IOT device**, henceforth referred as the **Device**, typically connects to a Cloud, henceforth referred as the **Server**, for a short duration to send data and then disconnects from the Server. 

The Device can thought of to be in either of the two states, mentioned below:
**Online State:** The Device is connected to the Server and can exchange data. 
**Offline / Sleep State:** The Device is not connected to the Server and can not exchange data. 
Typically, there are other States as well that have been omitted here for simplicity. 

Since the IOT devices mostly operate on battery, it is a best practice to keep Devices in Sleep State and bring them Online only when needed. For instance, a Health Care Device will mostly be in Sleep State and will periodically come Online only 3-4 times a day to upload data to the Server. 

However, there will be times when the Server wants to do an ad-hoc query on the Device and therefore wants the Device to connect to the Server. For instance, Doctor wants to get the latest report so Server will bring the Device Online and then query the device for recent readings. 

# Solution
In this project, we will demonstrate how the Server can send a SMS to wake-up a Device in Sleep state and bring the Device to Online state. 

Use-Case: The Server will send a SMS to the device, which is in Sleep state. The device will come out of Sleep and will establish connectivity to Server and become Online.

At the end of this tutorial, you will learn:
1. How to setup a cellular modem on a Raspberry Pi
2. How to connect the modem to the Aeris Network
3. How to use AerPort to send secure SMS
4. How to read the SMS on the Pi.
5. How to read the SMS and send data to the AWS IOT Cloud.

# Inventory and connectivity
Below inventory is used:
* Aeris IOT SIM
* Huawei Dongle / Modem
* Raspberry Pi with Raspbian OS
* HDMI cable to connect to Monitor (Device Display)
* USB Keyboard & Mouse to connect to Raspberry Pi
* One Laptop as Server Display (Aerport and Amazon IOT)
* AWS IOT Account

![](/home/vikram/Downloads/IMG_2777.JPG /home/vikram/Downloads/IMG_2778.JPG)