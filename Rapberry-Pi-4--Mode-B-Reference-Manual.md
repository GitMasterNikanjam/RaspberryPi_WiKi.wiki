![image](https://github.com/GitMasterNikanjam/RaspberryPi/assets/19185155/f555bfa5-8979-4ecb-8a0d-60e5776dd8ba)

# Specifications
- Broadcom BCM2711, Quad core Cortex-A72 (ARM v8) 64-bit SoC @ 1.8GHz   
- 1GB, 2GB, 4GB or 8GB LPDDR4-3200 SDRAM (depending on model)   
- 2.4 GHz and 5.0 GHz IEEE 802.11ac wireless, Bluetooth 5.0, BLE   
- Gigabit Ethernet   
- 2 USB 3.0 ports; 2 USB 2.0 ports.    
- Raspberry Pi standard 40 pin GPIO header (fully backwards compatible with previous boards)   
- 2 × micro-HDMI® ports (up to 4kp60 supported)   
- 2-lane MIPI DSI display port    
- 2-lane MIPI CSI camera port   
- 4-pole stereo audio and composite video port   
- H.265 (4kp60 decode), H264 (1080p60 decode, 1080p30 encode)   
- OpenGL ES 3.1, Vulkan 1.0   
- Micro-SD card slot for loading operating system and data storage   
- 5V DC via USB-C connector (minimum 3A*)   
- 5V DC via GPIO header (minimum 3A*)   
- Power over Ethernet (PoE) enabled (requires separate PoE HAT)   
- Operating temperature: 0 – 50 degrees C ambient   
- A good quality 2.5A power supply can be used if downstream USB peripherals consume less than 500mA in total.   

![image](https://github.com/GitMasterNikanjam/RaspberryPi/assets/19185155/2037a891-e86b-44cb-93ef-2f63afdb2d3d) 

# WARNINGS
- This product should only be connected to an external power supply rated at 5V/3A DC or 5.1V/ 3A DC
minimum1   
- Any external power supply used with the Raspberry Pi 4 Model B shall comply with relevant
regulations and standards applicable in the country of intended use.   
- This product should be operated in a well-ventilated environment and, if used inside a case, the case
should not be covered.   
- This product should be placed on a stable, flat, non-conductive surface in use and should not be
contacted by conductive items.   
- The connection of incompatible devices to the GPIO connection may affect compliance and result in
damage to the unit and invalidate the warranty.  
- All peripherals used with this product should comply with relevant standards for the country of use
and be marked accordingly to ensure that safety and performance requirements are met. These
articles include but are not limited to keyboards, monitors and mice when used in conjunction with
the Raspberry Pi.  
- Where peripherals are connected that do not include the cable or connector, the cable or connector
must offer adequate insulation and operation in order that the relevant performance and safety
requirements are met.  

![image](https://github.com/GitMasterNikanjam/RaspberryPi/assets/19185155/8df70d27-3a3e-44d3-892e-dbc0c8c62d28)  

![image](https://github.com/GitMasterNikanjam/RaspberryPi/assets/19185155/1bdc95b5-6ee3-484d-bd47-2b5480dcc2ff)

![image](https://github.com/GitMasterNikanjam/RaspberryPi/assets/19185155/6b2d9de5-ba76-41e3-859d-a741dfa1e3cb)

<html>
<body>
<!--StartFragment-->

Function | Name | Pin no. | Pin no. | Name | Function
-- | -- | -- | -- | -- | --
DC power | 3.3 V | 1 | 2 | 5 V | DC power
I2C (SDA) | GPIO 2 | 3 | 4 | 5 V | DC power
I2C (SCL) | GPIO 3 | 5 | 6 | GND |  
GPCLK0 | GPIO 4 | 7 | 8 | GPIO 14 | UART (TXD0)
  | GND | 9 | 10 | GPIO 15 | UART (RXD0)
  | GPIO 17 | 11 | 12 | GPIO 18 | PCM CLK (I2S)
  | GPIO 27 | 13 | 14 | GND |  
  | GPIO 22 | 15 | 16 | GPIO 23 |  
DC power | 3.3 V | 17 | 18 | GPIO 24 |  
SPI (MOSI) | GPIO 10 | 19 | 20 | GND |  
SPI (MISO) | GPIO 9 | 21 | 22 | GPIO 25 |  
SPI (CLK) | GPIO 11 | 23 | 24 | GPIO 8 | SPI (CE0)
  | GND | 25 | 26 | GPIO 7 | SPI (CE1)
I2C EEPROM | GPIO 0 | 27 | 28 | GPIO 1 | I2C EEPROM
  | GPIO 5 | 29 | 30 | GND |  
  | GPIO 6 | 31 | 32 | GPIO 12 | PWM0
PWM1 | GPIO 13 | 33 | 34 | GND |  
PCM FS (I2S) | GPIO 19 | 35 | 36 | GPIO 16 |  
  | GPIO 26 | 37 | 38 | GPIO 20 | PCM DIN (I2S)
  | GND | 39 | 40 | GPIO 21 | PCM Dout (I2S)

<!--EndFragment-->
</body>
</html>

## Raspberry Pi PWM Pins
PWM stands for Pulse Width Modulation and it is used to control motors, define varying levels of LED brightness, define the color of RGB LEDs, and much more.    
The Raspberry Pi has 4 hardware PWM pins:   
**GPIO 12, GPIO 13, GPIO 18, GPIO 19.**   
You can have software PWM on all pins.    

## Raspberry Pi ADC Pins
The Raspberry Pi doesn’t have any ADC pins—it doesn’t include an analog-to-digital converter. So, you need to convert the analog signal to a digital signal using an analog-to-digital-converter like the [MCP3008 chip](https://makeradvisor.com/tools/mcp3008-analog-to-digital-converter/).  

## Raspberry Pi Serial (UART) Pins
The UART pins can be used for Serial communication. The Raspberry Pi Serial (UART) pins are:   

**TX: GPIO 14**  
**RX: GPIO 15** 

## Raspberry Pi SPI Pins
SPI stands for Serial Peripheral Interface, and it is a synchronous serial data protocol used by microcontrollers to communicate with one or more peripherals. This communication protocol allows you to connect multiple peripherals to the same bus interface, as long as each is connected to a different chip select pin.  

For example, your Raspberry Pi board can communicate with a sensor that supports SPI, another Raspberry Pi, or a different microcontroller board. These are the Raspberry Pi SPI pins:  

**MOSI: GPIO 10**  
**MISO: GPIO 9**  
**CLOCK: GPIO 11**  
**CE0 (chip select): GPIO 8**  
**CE1 (chip select): GPIO 7**  

By default the Pi allows you to use SPI0 with chip select pins on CE0 on GPIO 8 and CE1 on GPIO 7.  
You can enable SPI1 with a dtoverlay configured in "/boot/config.txt", for example: 
 
```
dtoverlay=spi1-3cs  
```  
The implementation of SPI1 allows for a fair bit of flexibility. There three overlays, a 1CS, 2CS and 3CS option. If you only need to control one device use the 1CS option. You can expand to more CS lines later  
```
#enable spi1 with a single CS line
dtoverlay=spi1-1cs

#enable spi1 with two CS lines
dtoverlay=spi1-2cs

#enable spi1 with three CS lines
dtoverlay=spi1-3cs 
```
SPI1 pins are GPIO 16, 17, 18, 19, 20, 21   

**MOSI: GPIO 20**  
**MISO: GPIO 19**  
**CLOCK: GPIO 21**  
**CE0 (chip select): GPIO 18**  
**CE1 (chip select): GPIO 17**   
**CE2 (chip select): GPIO 16**   
 
![image](https://github.com/GitMasterNikanjam/RaspberryPi/assets/19185155/a7a48956-fbcf-4b7c-90c0-c12b14e70a16)

## Raspberry Pi I2C Pins
I²C means Inter-Integrated Circuit, and it is a synchronous, multi-master, multi-slave communication protocol. It allows you to establish communication with other microcontroller devices, sensors, or displays, for example. You can connect multiple I2C devices to the same pins as long they have a unique I2C address.  

The Raspberry Pi I2C pins are GPIO 2 and GPIO 3:  

**SDA: GPIO 2**  
**SCL: GPIO 3**  
If you want to use I2C, you need to enable the I2C communication interface first.    

