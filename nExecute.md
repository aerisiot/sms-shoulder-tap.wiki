1. Switch the Huawei Dongle to Hilink mode, refer[Install OS and Control the Modem](https://github.com/aerisiot/sms-shoulder-tap/wiki/Install-OS-and-Control-the-Modem) for steps.

2. Re-start the PI. 

On restart, Client Program will automatically invoke a shell script that will create a connection to Server and will start sending data to the Server. 

3. Check the Test Screen on Server, it will show data coming into the Server from the PI.

   [[images/awsMQTTData.png]]

4. Since the Device is configured to go to Sleep after approximately 12 seconds, the Client on the Device will stop sending data and will go to Sleep. i.e. the PI will reboot automatically and on-restart the Device will be in Sleep State and the Huawei Dongle will be in Serial Mode.

5. Now, log-in into the Aerport Application and send a SMS to the Device. 

   [[images/aerPortSMS.png]]

   Below steps are for Observation and Verification only. No manual action is required. 

6. Device will receive the SMS and PI will reboot automatically. 

7. After reboot, the Device will be in Hilink mode. Verify this by seeing the Connectivity icon on top right. 

8. Device will automatically start sending data to the Server. 

9. Verify this by checking the Server console, i.e. same as step 3 above. 

10. Device will go back to Step 4 above.