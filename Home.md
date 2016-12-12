Homework #4

 

1. This project is meant to connect the Alexa Voice Service to your Raspberry Pi. Using Alexa and Raspberry Pi together allows you to ask your Raspberry Pi a question or give it a command and it will talk back to you. Alexa can even tell you a joke. 

2. The things you will need to complete this project are your Raspberry Pi, an SD card, a computer, the USB cable, the link for putty codes, and the button that connects the GND and GPIO 18.

Use this link:
http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html



3. First Part: Make an Amazon Developer Account

1. Create a developer account at developer.amazon.com. 

2. Log into your Amazon Developer Account.

3. Click on the Alexa, and then click “Register a Product Type of Device.”

4. Edit the name of your device type and display name (Use “Raspberry Pi” for both), then click Next.

5. Under the Security Profile, click “Create New Profile.”

6. Under the General tab, name your profile and description. Click Next.

7. Remember the Product ID, Client ID, and Client Secret that the site generates for you.

8. Click the “Web Settings” tab, then click the Edit button next to your profile dropdown.

9. Next to “Allowed Origins”, click “Add Another” and type in exactly: http://localhost:5000
 
10. Next to “Allowed Return URLs”, click “Add Another” and type in exactly: http://localhost:5000/code Click Next.

11. Click the “Device Details” tab. Choose a category, and write a description. Next choose “longer than 4 months/TBD”, and 0”0” for the last one. Click Next.

12. Finally, click “No” in the “Amazon Music” and Click Save.


Second Part: Clone
 
1. Open a terminal window for the Raspberry Pi and type: “cd Desktop” and press Enter.

2. Type git clone https://github.com/sammachin/AlexaPi.git, and press Enter.

3. Type “cd AlexaPi”


Third Part: Install Alexa in Raspberry Pi 

1. Log in using a terminal window. Use the login name “pi”, and password “raspberry”.

2. Type “sudo ./setup.sh”, and “y”.

3. Type your Product ID that you wrote down before.

4. Copy and paste the description.

5. Copy and paste the Profile ID.

6. Copy and paste the Client ID.

7. Copy and paste the Client Secret.

8. In a new browser, type your IP address and click continue. This installs the Alexa Service into your raspberry pi.

9. Type “sudo nano creds.py”, and type “refresh token+=”

10. To test if the installation process worked, type “ python main.py”



Fourth Part: Making Raspberry Pi Start Alexa Automatically

1. Type “nano alexa.sh”

2. Type “result=`ps aux | grep -i "main.py" | grep -v "grep" | wc -l`if [ $result -lt 1 ] then “sudo python /home/pi/AlexaPi/main.py & fi”

3. Type “crontab –e” then “sh /home/pi/alexa.sh”


Fifth Part: Speaking to Alexa

Speak to Alexa. Ask Alexa simple questions such as “What is the weather in Philadelphia?” If you installed Alexa correctly, you should hear a response.


4. Summary

By connecting Alexa to your Raspberry Pi, you are able to ask Alexa questions to make your life easier and have faster information available. Your Raspberry Pi must be connected to the internet in order to work. As long as you complete all the steps using the appropriate codes, this process should result in your Raspberry Pi being able to answer questions and perform commands such as telling jokes or singing songs. 