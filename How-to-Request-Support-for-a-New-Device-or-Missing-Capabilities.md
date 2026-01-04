If you have added your device to Homey but some capabilities available in the official Ledvance mobile app are missing, you can help me and yourself to extend the app’s functionality by following the steps below:

0. Install the latest test version of the app: https://homey.app/en-hu/app/com.heszi.ledvance-wifi/Ledvance-Smart+-Wifi/test/
1. Choose the closest matching device type during the Homey pairing process.  
2. Install the device manually by entering the required information.  
3. Create an Advanced Flow using the trigger card: **Device dp refresh**.  
4. Connect the trigger card to a Timeline **Create notification with…** action and select **Raw JSON data**.
5. Save the Advanced Flow.  
6. In the official Ledvance app, change the capabilities that are missing in Homey a few times.  
7. Open the Homey notification to view the raw key/value data sent by the device.  
8. Collect the missing capability data (Key, Min value, Max value).  
9. Create a GitHub issue with the collected data and the required details.

**Example:**

    Device name: Ledvance SMART+ Planon Plus Multicolor
    Device MAC address: 50:8a:06:b4:30:05
    Device picture: (attach an image at least 500x500px, preferably from an official source such as the Ledvance website)
    
    Device capabilities:
        Key: 23
        Min value: 0
        Max value: 1000
        Description: Sets the panel dimming level
    
        Key: 20
        Min value: false
        Max value: true
        Description: Turns the panel on and off


10. Wait until I review and add support for the device or capability.  
11. Download the latest version of the app.  
12. Enjoy your fully working device.

<img width="1047" height="366" alt="image" src="https://github.com/user-attachments/assets/4c5d8979-c5c0-4940-b561-9b210da0168b" />