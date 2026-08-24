
Step 1: Install Putty
Went to Google and search Putty and click on the first link and install putty
GO thought the basic installment of Putty and then after installing open putty
Step 2: Connect to the Switch
The switch is on COM3 and sets the setting to 9600 baud, 8 data bits, no parity, and 1 stop bit.
Then open the terminal
Then Unplug the switch while the terminal is open, plug back in the switch and press and hold the mode button and SYST will light up
NOTE: If you see Switch> or MultiLayerSwitch>, the interruption failed. Unplug the power and try again.
Step 3: Initialize Flash and Rename Config
Type flash_init and press 
Enter.Type load_helper and press (Skip not all switches require it)
 Enter.Type dir flash: to view your files and confirm the configuration file name (config.text).
Type rename flash:config.text flash:config.text.old to bypass the old settings.
Type boot and press Enter to start the switch without a password.
Step 4: reset password
Skip the initial setup/configuration dialog by typing no when prompted.
Press Enter to get the Switch> prompt, then type enable.
Type rename flash:config.text.old flash:config.text to bring back your old configuration file name.
Type copy flash:config.text running-config to load the configuration into memory. 
Press Enter to accept the default file name.
Enter global configuration mode by typing configure terminal.
Set a new enable secret password by typing enable secret [new_password].
Save your changes by typing write memory after exiting the console with “exit”
Type reload to restart the switch normally.
