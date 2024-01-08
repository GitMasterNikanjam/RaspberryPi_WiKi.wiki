You can use the gpio readall command to display a table of the GPIO pin mappings for different numbering schemes on your Raspberry Pi. This command is available if you have WiringPi installed. Here's how you can use it:    

Open a terminal on your Raspberry Pi.   

Run the following command:    
'''bash
gpio readall
'''bash  
This command will display a table showing the GPIO pin mappings for various numbering schemes, including physical pin numbers, WiringPi pin numbers, and Broadcom SOC channel numbers.   

The output will look something like this:     

![image](https://github.com/GitMasterNikanjam/RaspberryPi_utility/assets/19185155/82d5977a-7caa-4424-a2a7-7dd5a5504844)

The table provides information about each GPIO pin, including BCM, WiringPi, and physical pin numbers, as well as the corresponding mode (IN, OUT, ALT0, etc.). The V column indicates whether the pin is at a high voltage, and the Name column provides additional information about the function of the pin.