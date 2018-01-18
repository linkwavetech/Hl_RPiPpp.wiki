USER GUIDE: 4G (HL7692) PiloT HAT for Raspberry Pi

The PiloT® is a WAN communications board which provides a 2G / 3G / 4G
wireless interface for the Raspberry Pi 2 and 3. Conforming to the HAT
specification, the PiloT® also provides location information using an
on-board GNSS* solution.


**Using the PiloT®**

Please note: this document provides instructions for using the 4G (HL7692) variant of the PiloT® over the USB serial port.
The following instructions are based on use of Raspbian Stretch.

Firstly, download the files necessary for pppd usage here: https://github.com/linkwavetech/Hl_RPiPpp 
Store these scripts in a file on the Raspberry Pi.
Note: please ensure your file names are created without spaces.

**Update the device’s package lists by entering the following command:**
sudo apt-get update

**Upgrade software:**
sudo apt-get upgrade

**Install Minicom using the following command:**
sudo apt-get install minicom 

_**PiloT® power supply control**_
The PiloT® power supply is controlled by  Raspberry Pi GPIO pin 6. A logic “1” output enables a power supply regulator which supplies the PiloT® with power. Note that the regulator may switch on by default when power is applied to the Raspberry Pi.

_**PiloT® HL module ON/OFF control**_
The PiloT® module ON pin is used to turn on the HL module’s internal power supply. 
The PiloT® module ON pin is GPIO21 on the Raspberry Pi.
The HL module may automatically power on when the PiloT® power supply powers on. Once the module is powered off, the ON pin will need to be pulsed to turn the module back on again.

**To power on, insert the following commands: **
gpio –g mode 6 out
gpio –g write 6 1
gpio –g mode 21 out
gpio –g write 21 1
sleep 2
gpio –g write 21 0

**_Copy scripts for PPPD usage_**
**Copy the scripts downloaded earlier for pppd to use by accessing the directory where the documents are located:**
cd _file_name_

**Then, enter the following commands:**
sudo apt-get install ppp
sudo cp pppPilot /etc/ppp/peers/
sudo cp chatUp /etc/chatscripts/
sudo cp chatDown /etc/chatscripts/

_**Configure HL module**_
The chat script is written to automate configuration on modem APN, PAP or CHAP authentication settings. Alternatively, this can be carried out manually using a terminal and AT commands.
Please note:
•	The example uses PAP authentication
•	If using a physical serial port, baud rate and handshake settings will be needed.
•	This script only needs to be run when the modem settings need to be changed - the modem retains the settings after a power cycle
•	PPP’s built in authentication isn't used as not all modules respond to this.

**Staying in the directory where the ppp documents are stored, edit the file “chatHLsetup” to match the credentials required for your SIM cards by entering:**
sudo nano chatHLsetup

If the SIM doesn't require authentication credential settings, set both the username and password to empty strings (""). 

**Then execute the  chat script as follows:**
chat –v –f ./chatHLsetup > /dev/ttyACM0 < /dev/ttyACM0


Save file (hold A & X + click Y, then enter)

_**Make an IP connection**_
**To make an IP connection with the HL module on-board the PiloT, enter:**
sudo pppd /dev/ttyACM0 115200 call pppPilot

_**Check script execution**_
**Open a new shell terminal.**
Enter:
tail –f /var/log/syslog

Wait around 10 seconds for the connection to be made.

**_Check IP interface_**
**To check the IP interface, use a Raspberry Pi shell session to enter the following:**
ifconfig ppp1


**Test communication with another host by using a ping command followed by a URL:**
ping _<web address>_

To stop ping output, press ctrl + C. 

_**Talk to the modem directly from the Raspberry Pi**_
****In a new shell session, access Minicom by entering the following:****
**To connect over USB:**
sudo minicom –D /dev/ttyACM2

You are now able to use AT commands to communicate with the HL module on the PiloT®.
For a full list of AT commands for the Sierra Wireless HL modules, visit the Source.

_**LED function**_
**For LED function activation, enter the following commands in minicom (minicom –D /dev/ttyACM2):**

**To monitor network connections, use of the left LED is recommended. To use the LED to indicate whether the PiloT is connected to the network, enter the following command:**
at+ksync=2,7	

**To switch off the left LED, send:**
at+ksync=0

**To switch on the right LED, send:**
at+kgpio=8,1

**To switch off the right LED, send:**
at+kgpio=8,0

For further details, please see the HL Series command guide. 
To exit Minicom, hold ctrl + A, then press ‘X’ and enter.

_**Connecting to the PiloT® via a UART port**_
**Enable handshaking on the serial port, enter the following commands:**
gpio –g mode 16 ALT3
gpio –g mode 17 ALT3

**To redirect the system console and stop login prompts being sent over the serial port, enter:**	
sudo raspi-config

Then go to Interfacing Options > Serial 
Answer ‘No’ to “Would you like a login shell to be accessible over serial?”  
Answer ‘Yes’ to “Would you like the serial port hardware to be enabled?”
Tap to finish and click ‘Yes’ to reboot.

**To connect to Minicom over the serial port:**
sudo minicom -D /dev/ttyAMA0

Check that AT commands are working by typing AT and pressing enter.
This should respond ‘OK’.

To exit Minicom, hold ctrl + A, then press ‘X’ and enter.

_**Power off**_
**To power down the PiloT, open Minicom (minicom –D /dev/ttyACM2) and enter the following:**
at+cpof

**Exit Minicom, allow a five second delay, then, in a Raspberry Pi shell session, enter the following:	**
gpio -g write 6 0	
