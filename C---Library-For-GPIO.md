When it comes to accessing GPIO (General Purpose Input/Output) pins on a Raspberry Pi using C or C++, there are several libraries available. These libraries provide interfaces to interact with GPIO pins programmatically. Here are some of the most commonly used ones, sorted by popularity and functionality:    

### WiringPi:    

WiringPi is one of the most popular GPIO libraries for Raspberry Pi.    
It provides a simple interface for accessing GPIO pins, including digital I/O, PWM, and SPI.    
Supports C/C++ and other languages through wrappers.    
Developed by Gordon Henderson.    
Website: [WiringPi](http://wiringpi.com/)    

### BCM2835:    

BCM2835 library provides access to GPIO, SPI, and I2C peripherals on the Raspberry Pi.   
It's a low-level library, giving you direct register access.   
Useful for more advanced users who need fine-grained control over hardware.    
Website: BCM2835   

### pigpio:    

pigpio is a library for the Raspberry Pi GPIO control, which includes GPIO, PWM, and servo control.    
It offers a daemon that can be used to control GPIO pins remotely over the network.    
Supports Python, C, and other languages.   
Developed by Joan, who also created WiringPi.   
Website: pigpio   

### libgpiod:    

libgpiod is a C library and tools for interacting with the GPIO character device in Linux.    
Provides a modern and robust interface to GPIO, supporting GPIO manipulation, event detection, and line configuration.    
Not specific to Raspberry Pi but widely used across various Linux-based platforms.    
Website: libgpiod  
  
### sysfs interface:     

The sysfs interface provides GPIO access through the /sys/class/gpio file system.    
While not a library per se, it's a built-in feature of the Linux kernel.    
Allows GPIO access by reading and writing to files in the sysfs filesystem.    
Provides basic GPIO functionality but lacks some features compared to other libraries.    
This interface can be accessed directly from C or C++ programs without the need for additional libraries.   
 
**These libraries provide different levels of abstraction and functionality, catering to various requirements and preferences of developers. Depending on your project's needs and your familiarity with low-level hardware programming, you can choose the library that best fits your use case.**    

there are a few other libraries for accessing GPIO on Raspberry Pi using C or C++. While these may not be as widely used or feature-rich as the ones mentioned earlier, they still offer alternatives for specific use cases:   

### RPi.GPIO:   

Originally developed for Python, RPi.GPIO also has a C extension available.    
Provides basic GPIO functionality similar to its Python counterpart.    
Suitable for users already familiar with RPi.GPIO in Python who want to use a similar interface in C or C++.    
Website: RPi.GPIO   

### PiGPIO:   

PiGPIO is a library for controlling the GPIO pins of a Raspberry Pi using C or C++.   
It's a lightweight library designed for simple GPIO tasks.    
Offers basic GPIO manipulation functions.    
Website: PiGPIO   
 
### MMAL (Multi-Media Abstraction Layer):    

MMAL is primarily a multimedia framework on the Raspberry Pi, but it also provides access to camera and video functionality, which may indirectly involve GPIO control.   
While not a dedicated GPIO library, it can be used for GPIO-related tasks in multimedia applications.   
Suitable for projects requiring multimedia functionalities along with GPIO control.     
Website: MMAL   

**These libraries provide additional options for developers working with GPIO on Raspberry Pi in C or C++. Depending on your specific requirements, one of these libraries might be a better fit for your project.**      

Here are a couple more libraries for accessing GPIO on Raspberry Pi using C or C++:    

### libbcm2835:     

Similar to BCM2835 library, libbcm2835 provides access to GPIO, SPI, I2C, and PWM on Raspberry Pi.    
Offers a simple and straightforward API for GPIO operations.    
It's a lightweight library suitable for basic GPIO tasks.    
Website: libbcm2835    

### libperiphery:    

libperiphery is a peripheral I/O (GPIO, SPI, I2C, PWM) library for Linux using C or C++.    
Supports multiple platforms including Raspberry Pi.    
Provides a clean and easy-to-use interface for GPIO access.   
Offers features like GPIO polling and interrupts.    
Website: libperiphery     

**These libraries add to the list of options available for developers working with GPIO on Raspberry Pi using C or C++. Depending on your project requirements and personal preferences, you can explore these libraries to find the best fit.**

here's a sorted list of GPIO libraries for Raspberry Pi using C or C++, considering popularity, functionality, and community support:   

**WiringPi**    
**pigpio**   
**libgpiod**  
**BCM2835**    
**libbcm2835**   
**libperiphery**   
**RPi.GPIO**   
**PiGPIO**   
**MMAL**   

let's compare these GPIO libraries for Raspberry Pi in terms of various aspects:   

### WiringPi:    

**Pros:**   
- Simple and easy-to-use API.   
- Good documentation and community support.   
- Supports a wide range of functions including GPIO, PWM, and SPI.  
**Cons:**  
- Development has halted, and there are concerns about its future compatibility with newer Raspberry Pi models.   
- Some users find its performance to be lacking compared to other libraries.  
 
### pigpio:   

**Pros:**    
- Provides comprehensive functionality including GPIO, PWM, and servo control.   
- Supports remote GPIO access over the network.    
- Active development and good community support.   
**Cons:**   
- Requires running a daemon for network access, which might be considered overhead for some applications.   
- Initialization overhead can be higher compared to other libraries.   

### libgpiod:   

**Pros:**   
- Modern, robust, and standardized interface.   
- Provides advanced features like event detection and line configuration.   
- Not specific to Raspberry Pi, making it suitable for use across various Linux-based platforms.   
**Cons:**  
- Overhead of using the character device interface might be higher compared to direct register access.   
- Requires Linux kernel 4.8 or newer.  

### BCM2835:    

**Pros:**   
- Provides direct register access for low-level GPIO control.   
- Lightweight and suitable for advanced users who need fine-grained control.   
**Cons:**   
- Requires understanding of the Raspberry Pi's hardware registers, making it less beginner-friendly.   
- Lack of high-level abstractions might result in more complex code for simple tasks.    

### libbcm2835:    

**Pros:**    
- Similar to BCM2835 but with a more user-friendly API.   
- Provides access to GPIO, SPI, I2C, and PWM.   
**Cons:**   
- Limited documentation compared to other libraries.   
- Not as actively maintained as some other options.    

### libperiphery:   

**Pros:**   
- Supports multiple platforms including Raspberry Pi.   
- Provides clean and easy-to-use API.   
- Offers advanced features like GPIO polling and interrupts.   
**Cons:**   
- Less widely known compared to some other libraries.   
- Might have fewer community resources and tutorials available.   

### RPi.GPIO:   

**Pros:**    
- Familiar interface for users already accustomed to RPi.GPIO in Python.   
- Simple and straightforward for basic GPIO tasks.   
**Cons:**    
- C extension might not be as widely used or supported as the Python version.   
- Limited functionality compared to more comprehensive libraries.   

### PiGPIO:   
 
**Pros:**   
- Lightweight library suitable for simple GPIO tasks.   
- Developed by the same author as pigpio.    
**Cons:**   
- Limited functionality compared to other libraries like pigpio.   
- May lack some advanced features required for more complex projects.   

### MMAL:    

**Pros:**    
- Primarily designed for multimedia applications but can indirectly access GPIO for certain tasks.   
**Cons:**    
- Not a dedicated GPIO library, so functionality is limited compared to purpose-built GPIO libraries.   
- Requires integration with multimedia functionalities, which might not be suitable for all projects.   
- These comparisons should help you evaluate the different libraries based on your project requirements, familiarity with hardware programming, and the - - level of functionality and support you need.   

-------------------------------------------

**WiringPi** and **pigpio** are among the most popular GPIO libraries for Raspberry Pi, both with sizable communities and good documentation.    

### WiringPi:    

WiringPi has been widely used and has a relatively large community.    
It offers good documentation and numerous tutorials available online.    
However, it's worth noting that development on WiringPi has halted, which might affect its future compatibility with newer Raspberry Pi models.    

### pigpio:     

pigpio is also highly popular and actively maintained.    
It has a large community of users and good documentation.    
pigpio's documentation includes comprehensive explanations and examples for its various features.    
Additionally, pigpio provides features like remote GPIO access over the network, which can be useful for certain applications.   

Considering popularity, community size, and documentation quality, **pigpio** stands out as a strong choice for GPIO programming on Raspberry Pi, especially for projects that require remote GPIO access or more advanced features. However, **WiringPi** remains a viable option as well, particularly for projects where remote access is not a requirement and compatibility with newer Raspberry Pi models is not a concern.        

**WiringPi** has been deprecated and is no longer actively maintained. This means that while it may still work for existing projects, it's not recommended for new development, especially considering potential compatibility issues with newer Raspberry Pi models and future software updates.    

In light of **WiringPi's** deprecation, **pigpio** remains a strong alternative, offering similar functionality along with active maintenance and community support. Other libraries like **libgpiod** and BCM2835 also provide viable alternatives, each with its own set of features and community support.       

It's important for developers to choose a GPIO library that is actively maintained, well-documented, and suitable for their specific project requirements. Considering the deprecation of **WiringPi**, exploring alternative libraries like **pigpio** would be advisable for new Raspberry Pi projects requiring GPIO access.      

## WiringPi   

**⚠️ This library was deprecated by its author in August 2019. As of 31st October 2023 nobody has shown an interest in properly maintaining it. Between this, and changes to GPIO in Rasberry Pi OS Bookworm and on the Raspberry Pi 5, this project is going nowhere. It has been archived to more clearly indicate this status.** 

An Unofficial mirror and ports of WiringPi project can found on https://github.com/WiringPi. This repository is the continuation of 'Gordon's wiringPi' which has been [deprecated](https://web.archive.org/web/20220405225008/http://wiringpi.com/wiringpi-deprecated/), a while ago.   

**WiringPi** is a popular C/C++ library for Raspberry Pi GPIO access. It provides a simple and straightforward interface to control GPIO pins. Developed by Gordon Henderson, WiringPi offers functions to configure and manipulate GPIO pins, PWM, I2C, SPI, and more. It supports various Raspberry Pi models and is widely used in the Raspberry Pi community. WiringPi is user-friendly and includes detailed documentation, making it a good choice for beginners.

To install WiringPi on your Raspberry Pi, you can use the following commands: 

```bash
sudo apt-get update
sudo apt-get install wiringpi
```
Another way to install manually WirringPi library from source at github. clone source and build it:   
```bash
# Clone the WiringPi repository from GitHub
git clone https://github.com/WiringPi/WiringPi.git

# Navigate to the WiringPi directory
cd WiringPi

# Build and install WiringPi
./build

# Check if WiringPi was installed successfully
gpio -v
```

You can then compile C/C++ programs using WiringPi with the `-lwiringPi` flag.

```
gcc -o test test.c -l wiringPi
```

Example C++ code snippet using WiringPi: 
```c++
#include <wiringPi.h>

int main() {
    wiringPiSetup();
    pinMode(1, OUTPUT);
    digitalWrite(1, HIGH);
    delay(1000);
    digitalWrite(1, LOW);
    return 0;
}
``` 
## bcm2835
The bcm2835 library is a lower-level library for GPIO control on Raspberry Pi. It provides direct register-level access to the Broadcom BCM2835 GPIO controller, which is used on Raspberry Pi boards. This library is more suitable for those who need low-level control and want to write highly optimized code. It can also be used for interfacing with SPI and I2C devices.  

To use bcm2835, you'll need to download and install it manually:   

**1- Update your Raspberry Pi:**   
Before installing any new software, it's a good idea to make sure your package lists are up to date. Open a terminal and run the following commands:   
```bash
sudo apt-get update
sudo apt-get upgrade
```
**2- Install the necessary dependencies:**    
The bcm2835 library has some dependencies that you need to install first:   
```bash
sudo apt-get install libi2c-dev
sudo apt-get install libx11-dev
```
**3- Download and install the bcm2835 library:**   
You can download the latest version of the bcm2835 library from the [official website](http://www.airspayce.com/mikem/bcm2835/). Once downloaded, unzip the archive, navigate to the directory, and follow these steps:   
 
```bash
wget http://www.airspayce.com/mikem/bcm2835/bcm2835-1.68.tar.gz
tar xvfz bcm2835-1.68.tar.gz
cd bcm2835-1.68
./configure
make
sudo make install
```  
For Using the Library, Including the library header file

```#include <bcm2835.h>```

When you compile you also need to include -lbcm2835 so the libraries object file is added to the final compilation.
For example at the command line:

```gcc clk.c -o clk -lbcm2835```

The configure script ensures that the library is configured for your system, and make compiles the source code.   

Example C++ code snippet using bcm2835:  
```c++
#include <bcm2835.h>

int main() {
    if (!bcm2835_init())
        return 1;

    bcm2835_gpio_fsel(RPI_GPIO_P1_12, BCM2835_GPIO_FSEL_OUTP);
    bcm2835_gpio_write(RPI_GPIO_P1_12, HIGH);
    bcm2835_delay(1000);
    bcm2835_gpio_write(RPI_GPIO_P1_12, LOW);

    bcm2835_close();
    return 0;
}
```
For compile the code enter: ``` gcc test.c -o test -l bcm2835  ```
for run: ``` sudo ./test```

if the code compile and run without any error, bcm2835 library successfully installed.

**Both WiringPi and bcm2835 are well-documented and widely used libraries, but WiringPi is often recommended for its higher-level abstractions and ease of use, while bcm2835 is preferred for low-level, optimized applications. Your choice between the two will depend on your project requirements and your familiarity with GPIO programming on the Raspberry Pi.**

## pigpio

To install and use the pigpio library on a Raspberry Pi, you'll need to follow these steps:    

Installation:    

First, ensure your Raspberry Pi is connected to the internet.   

Open a terminal window on your Raspberry Pi.    

Update the package list and install the pigpio library by running the following commands:   
```
sudo apt update
sudo apt install pigpio
```
Once the installation is complete, pigpio should be installed on your Raspberry Pi.   

Starting the pigpio Daemon:   

The pigpio library requires a daemon to be running in the background for GPIO access. You can start the pigpio daemon by running:   
```
sudo pigpiod
```
This command starts the pigpio daemon, which allows your programs to access GPIO pins.   
Using pigpio in Your C/C++ Program:   

Now, you can write your C/C++ program to interact with GPIO pins using the pigpio library.   

Ensure that you include the pigpio.h header file in your C/C++ program.   

Here's a simple example program that blinks an LED connected to GPIO pin 18:   
```cpp
#include <pigpio.h>
#include <stdio.h>
#include <unistd.h>

int main() {
    if (gpioInitialise() < 0) {
        printf("pigpio initialization failed.\n");
        return 1;
    }

    gpioSetMode(18, PI_OUTPUT); // Set GPIO 18 as output

    while(1) {
        gpioWrite(18, 1); // Turn LED on
        sleep(1);         // Delay for 1 second
        gpioWrite(18, 0); // Turn LED off
        sleep(1);         // Delay for 1 second
    }

    gpioTerminate(); // Release resources
    return 0;
}
```
Compile your program with the pigpio library. For example, if your program is named blink.c, you can compile it using:   
```
gcc -o blink blink.c -lpigpio -lrt -lpthread
```
Running Your Program:

After compiling, you can run your program by executing the compiled binary:   
```
./blink
```
You should see the LED connected to GPIO pin 18 blinking on and off.    

That's it! You've now installed and used the pigpio library to control GPIO pins on your Raspberry Pi using C/C++. Make sure to consult the pigpio documentation for more advanced usage and features.    