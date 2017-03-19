**Activate Aeris SIM**

Follow the [SIM activation process](http://neo.aeris.com/support/get-started/get-started-overview/) from Aeris to complete the SIM activation. Then note down the ICCID of your SIM card. You will need this ICCID later in other steps in this tutorial.

When you are still in the Aeris portal, note down the APN assigned for your SIM. It is "aer.aerisapn.net" for this project:

[[images/Selection_063.png]]

Finally, install the SIM card into the modem after your SIM is successfully activated in the Aeris portal.

**Create AWS IOT Account**

1. Create an AWS Account, if you don't already have one. 

2. Navigate to AWS Services console and search for IOT.

3. Select the AWS IOT Service.

[[images/awsIOT.png]]

4. Go to Connect → Configure a Device → Select Linux & Java → Get Started → Register a Thing... Complete the Wizard
[[images/awsRegistration.png]]

[[images/awsReg2.png]]

5. On completion, a connection kit can be downloaded. It will provide certificate, private key, startup script and java SDK.

6. Save the certificate and private key, rest can be ignored as it is already available in the Client code downloaded earlier.

7. i. Replace the certificate and private key in /home/pi/piDay/client with the ones downloaded in above step 6.

   ii. Replace $AWS_HOST in **/home/pi/piClient/client/start.sh** by the Endpoint value from the below screen on    AWS:

      [[images/awsEndpoint.png]]

       Similarly, replace $PUBLISH_DURATION by 10

8. Click Test and then subscribe to sdk/test/java with Quality of Service as 1, see image below.
[[images/awsMQTT.png]]

9. Click on Subscribe to topic and then click on the topic name.
[[images/awsMQTT2.png]]

10. Once the Device comes Online, it will send the data to Server and it can be seen this screen.


[Execute the Use Case >>](https://github.com/aerisiot/sms-shoulder-tap/wiki/Execute-the-Use-Case)