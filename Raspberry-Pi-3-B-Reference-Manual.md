![image](https://github.com/GitMasterNikanjam/RaspberryPi_utility/assets/19185155/569dd3e8-4f0c-4265-b529-6641763f4774)

![image](https://github.com/GitMasterNikanjam/RaspberryPi_utility/assets/19185155/fac2d160-4f9a-4aa3-90d6-16df74dc629d)

![image](https://github.com/GitMasterNikanjam/RaspberryPi_utility/assets/19185155/51a55ed0-421c-4654-8882-e35d01ca1a53)

The Raspberry Pi 3 Model B+ is the latest product in the Raspberry Pi 3 range,
boasting a 64-bit quad core processor running at 1.4GHz, dual-band 2.4GHz
and 5GHz wireless LAN, Bluetooth 4.2/BLE, faster Ethernet, and PoE capability
via a separate PoE HAT  

The dual-band wireless LAN comes with modular compliance certification,
allowing the board to be designed into end products with significantly reduced
wireless LAN compliance testing, improving both cost and time to market. 
    
The Raspberry Pi 3 Model B+ maintains the same mechanical footprint as both
the Raspberry Pi 2 Model B and the Raspberry Pi 3 Model B.   

# Warnings
  
- This product should only be connected to an external power supply rated at 5V/2.5 A DC. Any external power
supply used with the Raspberry Pi 3 Model B+ shall comply with relevant regulations and standards applicable
in the country of intended use.  
  
- This product should be operated in a well-ventilated environment and, if used inside a case, the case should
not be covered.    

- Whilst in use, this product should be placed on a stable, flat, non-conductive surface and should not be
contacted by conductive items.  
  
- The connection of incompatible devices to the GPIO connection may affect compliance, result in damage to
the unit, and invalidate the warranty.   

- All peripherals used with this product should comply with relevant standards for the country of use and be
marked accordingly to ensure that safety and performance requirements are met. These articles include but
are not limited to keyboards, monitors, and mice when used in conjunction with the Raspberry Pi.  

- The cables and connectors of all peripherals used with this product must have adequate insulation so that
relevant safety requirements are met.   

# Safety instructions
To avoid malfunction of or damage to this product, please observe the following:  

- Do not expose to water or moisture, or place on a conductive surface whilst in operation.  

- Do not expose to heat from any source; the Raspberry Pi 3 Model B+ is designed for reliable operation at normal
ambient temperatures.  
  
- Do not expose the printed circuit board to high-intensity light sources (e.g. xenon flash or laser) whilst in operation.
Take care whilst handling to avoid mechanical or electrical damage to the printed circuit board and connectors.   
Whilst it is powered, avoid handling the printed circuit board, or only handle it by the edges to minimise the risk of
electrostatic discharge damage.  


# Specification
The Raspberry Pi 3 Model B+ is the final revision in the Raspberry Pi 3 range.  

Broadcom BCM2837B0, Cortex-A53 (ARMv8) 64-bit SoC @ 1.4GHz  
1GB LPDDR2 SDRAM  
2.4GHz and 5GHz IEEE 802.11.b/g/n/ac wireless LAN, Bluetooth 4.2, BLE  
Gigabit Ethernet over USB 2.0 (maximum throughput 300 Mbps)  
Extended 40-pin GPIO header  
Full-size HDMI®  
4 USB 2.0 ports  
CSI camera port for connecting a Raspberry Pi camera  
DSI display port for connecting a Raspberry Pi touchscreen display  
4-pole stereo output and composite video port  
Micro SD port for loading your operating system and storing data  
5V/2.5A DC power input  
Power-over-Ethernet (PoE) support (requires separate PoE HAT)   

# GPIO and the 40-pin Header

A powerful feature of the Raspberry Pi is the row of GPIO (general-purpose input/output) pins along the top edge of the board. A 40-pin GPIO header is found on all current Raspberry Pi boards (unpopulated on Raspberry Pi Zero, Raspberry Pi Zero W and Raspberry Pi Zero 2 W). Prior to the Raspberry Pi 1 Model B+ (2014), boards comprised a shorter 26-pin header. The GPIO header on all boards (including the Raspberry Pi 400) have a 0.1" (2.54mm) pin pitch.

![image](https://github.com/GitMasterNikanjam/RaspberryPi_utility/assets/19185155/a5a76a78-a0e0-4ba7-aa4f-c43fc62317ef)

Any of the GPIO pins can be designated (in software) as an input or output pin and used for a wide range of purposes. 

![image](https://github.com/GitMasterNikanjam/RaspberryPi_utility/assets/19185155/4bd2dea1-5f7e-4172-8bd9-4199dcf0887b) 

# Voltages
Two 5V pins and two 3.3V pins are present on the board, as well as a number of ground pins (0V), which are unconfigurable. The remaining pins are all general purpose 3.3V pins, meaning outputs are set to 3.3V and inputs are 3.3V-tolerant.  

# Outputs
A GPIO pin designated as an output pin can be set to high (3.3V) or low (0V).  

# Inputs
A GPIO pin designated as an input pin can be read as high (3.3V) or low (0V). This is made easier with the use of internal pull-up or pull-down resistors. Pins GPIO2 and GPIO3 have fixed pull-up resistors, but for other pins this can be configured in software.  

# More
As well as simple input and output devices, the GPIO pins can be used with a variety of alternative functions, some are available on all pins, others on specific pins.  

# PWM (pulse-width modulation)

Software PWM available on all pins  

Hardware PWM available on GPIO12, GPIO13, GPIO18, GPIO19  

# SPI

SPI0: MOSI (GPIO10); MISO (GPIO9); SCLK (GPIO11); CE0 (GPIO8), CE1 (GPIO7)  

SPI1: MOSI (GPIO20); MISO (GPIO19); SCLK (GPIO21); CE0 (GPIO18); CE1 (GPIO17); CE2 (GPIO16)  

# I2C

Data: (GPIO2); Clock (GPIO3)

# EEPROM Data:  
(GPIO0); EEPROM Clock (GPIO1)  

# Serial

TX (GPIO14); RX (GPIO15)   

# GPIO pinout
A handy reference can be accessed on the Raspberry Pi by opening a terminal window and running the command pinout. This tool is provided by the [GPIO Zero](https://gpiozero.readthedocs.io/) Python library, which is installed by default in Raspberry Pi OS.

![image](https://github.com/GitMasterNikanjam/RaspberryPi_utility/assets/19185155/9804eb7d-0101-4314-a71e-f39174efacea)

For more details on the advanced capabilities of the GPIO pins see gadgetoid’s [interactive pinout diagram](http://pinout.xyz/).  

# WARNING 
While connecting up simple components to the GPIO pins is perfectly safe, it’s important to be careful how you wire things up. LEDs should have resistors to limit the current passing through them. Do not use 5V for 3.3V components. Do not connect motors directly to the GPIO pins, instead use an H-bridge circuit or a motor controller board.  

# Permissions
In order to use the GPIO ports your user must be a member of the gpio group. The pi user is a member by default, other users need to be added manually.

```
sudo usermod -a -G gpio <username>
```