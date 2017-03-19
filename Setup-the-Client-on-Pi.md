# Setting up the Client Code

**Software BOM for the Client:**

Following Software has been used to develop the Client:
* jdk 8
* slf4j and logback
* commons-io
* aws-iot-device-sdk-java
* shell scripts
* jackson
* eclipse paho
* Gammu to read SMS

**Instructions**

Please note that before executing below steps, remove the USB Dongle from Pi and connect Pi to your Wifi for faster execution.
1. The Java Client Source Code can be downloaded from Github (https://github.com/aerisiot/sms-shoulder-tap) and can then be extracted to a directory on the PI.
For now, download the Client.tar.gz by clicking [here.](https://github.com/aerisiot/sms-shoulder-tap/raw/master/client-0.0.1-SNAPSHOT-bin.tar.gz) 
2. Create a directory called piClient under /home/pi
3. i. Extract the client.tar.gz in /home/pi/piClient

   ii. Rename **client-0.0.1-SNAPSHOT** directory to **client**

   iii. Change the permissions on shell scripts in /home/pi/piClient/client

        chmod 755 start.sh

        chmod 755 sms_reboot.sh

4. Install Gammu

   a. `sudo apt-get install gammu-smsd` 

   b. `sudo leafpad /etc/gammu-smsdrc` and add 

       port = /dev/ttyUSB0
       
       RunOnReceive = /home/pi/piClient/client/sms_reboot.sh under [smsd]. 

5. Configure the Device to run a script at startup. Edit your crontab (`crontab -e`) and create an entry like this:
     
     `@reboot sudo /home/pi/piClient/client/start.sh`

6. Create environment variables as shown below:

   `sudo leafpad /etc/profile`

   Add below entries at the bottom of the file and save:

   `AWS_HOST="XXX.amazonaws.com"`

   `PUBLISH_DURATION=10`

    `export AWS_HOST`

    `export PUBLISH_DURATION`

[Setup the Server >>](https://github.com/aerisiot/sms-shoulder-tap/wiki/Setup-the-Server)