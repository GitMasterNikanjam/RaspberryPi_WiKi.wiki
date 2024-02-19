A real-time kernel, also known as a real-time operating system (RTOS) or real-time operating system kernel, is designed to provide predictable and deterministic responses to events and tasks in embedded systems and other applications where timing and reliability are critical. In the context of Raspberry Pi, which is a popular single-board computer, there is an RTOS called Preempt-RT, which is an extension for the standard Linux kernel to make it more suitable for real-time applications.  

Here's an overview of Preempt-RT and its use on the Raspberry Pi:  

- **Preempt-RT**   

Preempt-RT is not a standalone operating system but rather a set of patches and configurations that can be applied to the Linux kernel. These patches modify the Linux kernel to reduce latency and provide more predictable and deterministic response times, making it suitable for real-time tasks.
The goal of Preempt-RT is to enable real-time capabilities on a general-purpose operating system like Linux without the need for a dedicated RTOS.

- **Real-Time Characteristics:**  

Preempt-RT aims to minimize interrupt and task latencies in the Linux kernel. It achieves this by allowing kernel tasks to be preempted by higher-priority tasks, ensuring that high-priority tasks can execute immediately when needed.

- **Raspberry Pi and Preempt-RT:**  

Preempt-RT patches and configurations have been adapted for various Raspberry Pi models and Linux distributions.
Raspberry Pi is commonly used in applications where low-latency and real-time performance are important, such as robotics, industrial automation, and embedded systems.   

- **Benefits of Using Preempt-RT on Raspberry Pi:**  

Lower latency and more predictable response times for critical tasks.   
Improved suitability for real-time control and monitoring applications.   
Support for deterministic behavior, making it ideal for robotics and automation.   
Compatibility with a wide range of peripherals and hardware. 
  
- **Setting Up Preempt-RT on Raspberry Pi:**   

To set up Preempt-RT on a Raspberry Pi, you typically need to apply the Preempt-RT patches to the Linux kernel used by your distribution.
Precompiled kernel images with Preempt-RT support are also available for some Raspberry Pi models and distributions, simplifying the installation process.   
You may need to configure your application to run in a real-time priority, taking advantage of the improved kernel capabilities.   

- **Limitations:**   

While Preempt-RT improves real-time performance in Linux, it may not achieve the same level of real-time determinism as dedicated real-time operating systems.   
Careful tuning and system design are often required to make full use of the real-time capabilities provided by Preempt-RT.
Using Preempt-RT on a Raspberry Pi can be a cost-effective way to harness the benefits of real-time performance in applications that require low-latency and predictable timing. It's particularly useful for hobbyists, researchers, and developers working on real-time embedded systems with Raspberry Pi.   

----

This tutorial distills the information in the following documents into a step-by-step guide. Read these sites to best understand what each step is and how to make adjustments for your setup.

- (https://github.com/raspberrypi/linux): Kernel source tree for Raspberry Pi-provided kernel builds.  
- [RaspberryPi – The Linux Kernel](https://www.raspberrypi.com/documentation/computers/linux_kernel.html): This document discusses various ways of building, configuring and patching the kernel. The extra information such as cross-compilation can loose a new reader. This tutorial derives much from this documentation, therefore it is highly advantageous to read this site while following this tutorial.   
- [Linux RT Kernel](https://mirrors.edge.kernel.org/pub/linux/kernel/projects/rt/): This is the repository for the RT kernel patches.   

1)- Install the required tools to configure and build the kernel.   

```
sudo apt install git bc bison flex libssl-dev make libncurses5-dev
```

Install the 32-bit Toolchain for a 32-bit Kernel   
```
sudo apt install crossbuild-essential-armhf
```
Install the 64-bit Toolchain for a 64-bit Kernel  
``` 
sudo apt install crossbuild-essential-arm64
```

2)- To start in a clean way, make a subdirectory, e.g. rpi-kernel under your home directory: 

```
~$ mkdir ~/rpi-kernel
~$ cd ~/rpi-kernel 
~rpi-kernel$ mkdir rt-kernel
```
The subdirectory rt-kernel is for the compiled files.

3)- Clone the kernel source for the Raspberry Pi.    

```
~rpi-kernel$ git clone https://github.com/raspberrypi/linux
```
switch to your desired branch eg follow bellow:

```
~rpi-kernel$ cd linux
~rpi-kernel/linux$ git branch -a
~rpi-kernel/linux$ git checkout rpi-6.1.y
```

4)- Get the RT kernel patch and apply it.    

A)- Run the command uname -r to see which version of the Linux kernel you currently have installed. For this tutorial, uname returned “5.15.38-rt41-v8+” therefore, the code below is fetching the closest matching version of the patch.   

B)- Next search the [RT kernel patch site](https://mirrors.edge.kernel.org/pub/linux/kernel/projects/rt/) to find the kernel patch for your kernel version.    

C)- Update the command below with the correct version by replacing the section “/5.15/older/patch-5.15.36-rt41.patch.gz”.   

D)- Unzip the patch.   

E)- Patch the linux kernel with the RT patch. Again, you will need to edit the command to specify the correct version.   
```
wget https://mirrors.edge.kernel.org/pub/linux/kernel/projects/rt/5.15/older/patch-5.15.36-rt41.patch.gz
gunzip patch-5.15.36-rt41.patch.gz
cd linux
patch -p1 -i ../patch-5.15.36-rt41.patch
```
You need to set the following variable before starting to configure and/or compile the kernel source:   

. For 32-bit Configs:
```
~/rpi-kernel$ export ARCH=arm
~/rpi-kernel$ export CROSS_COMPILE=arm-linux-gnueabihf-
~/rpi-kernel$ export INSTALL_MOD_PATH=~/rpi-kernel/rt-kernel
~/rpi-kernel$ export INSTALL_DTBS_PATH=~/rpi-kernel/rt-kernel
```
. For 64-bit Configs:
```
~/rpi-kernel$ export ARCH=arm64
~/rpi-kernel$ export CROSS_COMPILE=aarch64-linux-gnu-  
~/rpi-kernel$ export INSTALL_MOD_PATH=~/rpi-kernel/rt-kernel
~/rpi-kernel$ export INSTALL_DTBS_PATH=~/rpi-kernel/rt-kernel
```

5)- Set the config variables based on this table and the version of your current kernel. This tutorial is building a 64-bit kernel.   

| 32bit Kernel | 32bit Kernel   |  32bit Kernel  | 64bit Kernel |
|   :---:      |     :---:      |    :---:      |    :---:     |
| Raspberry Pi1, Zero and Zero1 | Raspberry Pi2, 3, 3+ and Zero 2W |   Raspberry Pi 4, and 400  | Raspberry Pi 3, 3+, 4, 400 and Zero 2W |
| KERNEL=kernel  | KERNEL=kernel7  | KERNEL=kernel7l  | KERNEL=kernel8  |
|make bcmrpi_defconfig | make bcm2709_defconfig | make bcm2711_defconfig | make bcm2711_defconfig |

for example for 64bit Raspberry Pi 4:
```
~/rpi-kernel$ KERNEL=kernel8
~/rpi-kernel$ cd linux
~/rpi-kernel/linux$ make bcm2711_defconfig
~/rpi-kernel/linux$ CONFIG_LOCALVERSION="MY_CUSTOM_KERNEL"
```
**Customising the Kernel Version Using LOCALVERSION**    
In addition to your kernel configuration changes, you may wish to adjust the LOCALVERSION to ensure your new kernel does not receive the same version string as the upstream kernel. This both clarifies you are running your own kernel in the output of uname and ensures existing modules in /lib/modules are not overwritten.    

To do so, change the following line in .config:     
```
CONFIG_LOCALVERSION="-MY_CUSTOM_KERNEL"
```  
You can also change that setting graphically as shown in [the kernel configuration instructions](https://www.raspberrypi.com/documentation/computers/linux_kernel.html#configuring-the-kernel). It is located in "General setup" => "Local version - append to kernel release".    

The variables set the following:  

**ARCH:** the system architecture;   
**CROSS_COMPILE:** the path to the toolchain. If you cloned the tool repository into another directory, you need to change this path.  
**INSTALL_MOD_PATH:** the path, into where the compiled kernel modules (MOD) are going to be installed.  
**INSTALL_DTBS_PATH:** the path, into where the compiled DTB (Device Tree Blob) files are going to be installed.  

**Notes:**   

If you decided to clone, or compile the kernel in other directory, you need to modify these paths. Otherwise, you are going to get errors while compiling or configuring the kernel.  
Leave no spaces near the =.   
You can check the variable contain typing e.g. echo $INSTALL_MOD_PATH.   
If you close the terminal or sub-window in [Terminator](https://wiki.ubuntuusers.de/Terminator/), you need to set the variables again.   

6)- Using the menu config, follow these steps to configure the kernel for real-time.    

A)- Uncheck “Virtualization” in the main menu   
B)- Select “General setup —>”   
C)- Select “Preemption Model (Preemptible Kernel (Low-Latency Desktop)) —>”   
D)- Check “Fully Preemptible Kernel (Real-Time)”. This is listed if step 5 is completed.   
E)- Go up a level to “General setup —>”   
F)- Select “Timers subsystem –>”   
G)- Uncheck “Old Idle dynticks config” SEE: [Linux PREEMPT-RT kernel tuning example for EPICS IOC](https://epics.anl.gov/tech-talk/2018/msg01803.php)   
H)- Select “Timer tick handling (Idle dynticks system (tickles idle)) —>”    
I)- Check “Periodic timer ticks (constant rate, no dynticks)”   
J)- Check "Compile also drivers which will not load" at "General setup" Window       
K)- Go to Kernel Features --> Timer frequency         
L)- Change frequency to 500Hz or 1000Hz     
M)- Go to Device Drivers --> I2C Support -->      
N)- Check I2C support and I2C device interface    
O)  Check "Broadcom BCM2835 I2C controller" from "Device Drivers --> I2C support --> I2C Hardware Bus support"     
P)- Go to General setup -->     
Q)- Check "Enable kernel headers through /sys/kernel/kheaders.tar.xz"      
R)- Save and Exit   

```
make menuconfig
```
The most important configurations are:   

**Enable CONFIG_PREEMPT_RT_FULL:** Kernel Features → Preemption Model (Fully Preemptible Kernel (RT)) → Fully Preemptible Kernel (RT)    
**Enable HIGH_RES_TIMERS:** General setup → Timers subsystem → High Resolution Timer Support    
**Set CONFIG_HZ to 1000Hz (read the notes!):** Kernel Features → Timer frequency = 1000 Hz   

**Notes:**   

If you don't find the CONFIG_PREEMPT_RT_FULL option, you didn't switch the branch, and you are still on the master branch.   
CONFIG_PREEMPT_RT_FULL and HIGH_RES_TIMERS are set correctly per default. CONFIG_HZ is set to 100 Hz per default. If you need lower latencies, you can change it to 1000Hz, as I described above. Choosing 1000 Hz instead of 100 Hz will speed up the scheduling interval and things will get more responsive since latencies get lowered. The scheduling interval of the IRQ decreases too (be careful with this).    

7)- Build and install the kernel.   

- **for 32bit versions:**  
```
~/rpi-kernel/linux$ make -j4 zImage 
~/rpi-kernel/linux$ make -j4 modules 
~/rpi-kernel/linux$ make -j4 dtbs 
~/rpi-kernel/linux$ make -j4 modules_install 
~/rpi-kernel/linux$ make -j4 dtbs_install 
```

- **for 64bit versions:**  
```
~/rpi-kernel/linux$ make -j4 Image.gz   
~/rpi-kernel/linux$ make -j4 modules 
~/rpi-kernel/linux$ make -j4 dtbs 
~/rpi-kernel/linux$ make -j4 modules_install 
~/rpi-kernel/linux$ make -j4 dtbs_install 
```

Choose the right -jX parameter according to the number of processors that your host computer has. In my case 4.   
-jX option is setting for number of core of cpu to use building kernel.     
for know how many cpu cores are available for you host computer, use this command:     
```
nproc
```

**Note:**   
 The last line returned after installing modules_install reports the kernel version that you compiled, e.g.:   
```
DEPMOD  4.14.52-rt34-v7+
```

**Note:**
Somtimes after enter `make -j4 zImage`, error apeared:
```make: *** No rule to make target 'zImage'.  Stop.```
Confirm that zImage is indeed the correct target for your build. Depending on the kernel version and configuration, the target may be different. For example, it might be Image instead of zImage. You can check the available build targets by running make help.

You are going to need this information for the kernel deployment.   
    
Then, make just a blob of data at the end of the kernel image typing:  
```
~/rpi-kernel/linux$ mkdir $INSTALL_MOD_PATH/boot/
~/rpi-kernel/linux$ mkdir $INSTALL_MOD_PATH/boot/firmware/
~/rpi-kernel/linux$ mkdir $INSTALL_MOD_PATH/boot/firmware/overlays/
```  

For the 32-bit kernel:   
```
~/rpi-kernel/linux$ sudo cp arch/arm/boot/dts/*.dtb $INSTALL_MOD_PATH/boot/firmware/
~/rpi-kernel/linux$ sudo cp arch/arm/boot/dts/overlays/*.dtb* $INSTALL_MOD_PATH/boot/firmware/overlays/
~/rpi-kernel/linux$ sudo cp arch/arm/boot/dts/overlays/README $INSTALL_MOD_PATH/boot/firmware/overlays/
~/rpi-kernel/linux$ sudo cp arch/arm/boot/zImage $INSTALL_MOD_PATH/boot/firmware/$KERNEL.img
```

For the 64-bit kernel:    
```
~/rpi-kernel/linux$ sudo cp arch/arm64/boot/dts/broadcom/*.dtb $INSTALL_MOD_PATH/boot/firmware/
~/rpi-kernel/linux$ sudo cp arch/arm64/boot/dts/overlays/*.dtb* $INSTALL_MOD_PATH/boot/firmware/overlays/
~/rpi-kernel/linux$ sudo cp arch/arm64/boot/dts/overlays/README $INSTALL_MOD_PATH/boot/firmware/overlays/
~/rpi-kernel/linux$ sudo cp arch/arm64/boot/Image.gz $INSTALL_MOD_PATH/boot/firmware/$KERNEL.img
```

Another option is to copy the kernel into the same place, but with a different filename - for instance, kernel-myconfig.img - rather than overwriting the `$KERNEL.img` file. You can then edit the `/boot/config.txt` file to select the kernel that the Raspberry Pi will boot:       
```
~$ sudo nano /boot/config.txt   
# Add the following option:
kernel=kernel-myconfig.img
```
This has the advantage of keeping your custom kernel separate from the stock kernel image managed by the system and any automatic update tools, and allowing you to easily revert to a stock kernel in the event that your kernel cannot boot.   

Finally, plug the card into the Raspberry Pi and boot it!   

**Transfer the Kernel**   

After the compilation is completed, compress all files to tranfer them to the Raspberry Pi (read the item 5 of "Tips and Solutions" if you want that your Preempt-RT patched kernel lives alongside your normal kernel):    
```
~/rpi-kernel/linux$ cd $INSTALL_MOD_PATH
~/rpi-kernel/rt-kernel$ tar czf ../rt-kernel.tgz *
```
Then, transfer the resulting '.tgz' file to the Desktop Raspberry Pi using scp and your ssh credentials:  
```
~/rpi-kernel/rt-kernel$ cd ..
~/rpi-kernel$ scp rt-kernel.tgz pi@<ipaddress>:~/Desktop/tmp
```
Change <ipaddress> to the corresponding IP of your Raspberry Pi.  

**Installing the Kernel Image, Modules & Device Tree Overlays**    
Before you start doing this, be sure that you've already saved the important data from your Raspberry Pi (may be you should do a MicroSD card backup). The following commands replace the kernel, modules & device tree overlays without making any backup. That means, if it doesn't work because errors ocour, then you are not going to be able to boot your Raspberry Pi as usual. You can get your files from the MicroSD (e.g. connecting to your host computer), but the hardware is not going to boot. Be also aware t[here](https://www.raspberrypi.org/forums/viewtopic.php?f=29&t=197689) could be compatibility issues with some drivers. This tutorial helps you to install the kernel version 4.14.y. Discussion for kernel compatibilities are here.    

If you are sure to continue, type the following on the Raspberry Pi:    
```
~$ cd ~/Desktop/tmp
~/Desktop/tmp$ tar xzf rt-kernel.tgz
~/Desktop/tmp$ cd boot
~/Desktop/tmp/boot$ sudo cp firmware/*.dtb /boot/
~/Desktop/tmp/boot$ sudo cp firmware/overlays/*.dtb* /boot/overlays/
~/Desktop/tmp/boot$ sudo cp firmware/overlays/README /boot/overlays/
~/Desktop/tmp/boot$ sudo cp firmware/kernel-myconfig.img /boot/
```
Add the following entry to /boot/config.txt:   
```
~$ sudo nano /boot/config.txt   
# Add the following option:
kernel=kernel-myconfig.img
```
Change the version number corresponding to the kernel version that you've compiled.   

8)- If no errors have occurred, the final step is to reboot the computer. After the reboot, verify the new kernel by running uname -srvo.

```
uname -srvo
```
or 
 
```
uname -a
```
if something like this 
  
`Linux raspberrypi 4.19.71-rt24-v7+ #1 SMP PREEMPT RT Mon Aug 28 09:05:59 +0330 2023 armv7l GNU/Linux`

appeared, The real-time kernel installation was successful.  
 
----
## RealTime Test Benchmark  
RT-tests, also known as real-time tests, are a suite of benchmark tests specifically designed to evaluate the real-time performance and capabilities of a Linux-based real-time operating system (RTOS) or a real-time kernel. These tests are essential for determining whether a system can meet the stringent timing requirements of real-time applications. RT-tests can help identify issues such as task preemption latency, interrupt handling times, and other real-time characteristics.   

When it comes to the Raspberry Pi, a popular single-board computer, it's important to assess its real-time capabilities if you intend to use it for real-time applications. The RT-tests suite can be used to evaluate the real-time performance of a Raspberry Pi when running a real-time kernel.     

To make it easier to install and use the RT-tests suite on your Raspberry Pi, you can utilize the package manager and install it directly from the official repositories. Here's how you can do it:    

Open a Terminal: First, open a terminal on your Raspberry Pi. You can do this by clicking on the terminal icon or pressing Ctrl+Alt+T.   

Update Package Lists: Before installing any new software, it's a good practice to update your package lists to ensure you have the latest information about available packages. Run the following command:   
```
sudo apt update
```
Install RT-tests: You can use the apt package manager to install the RT-tests suite. Run the following command:   
```
sudo apt install rt-tests
```
if this bellow error appered!   
```
Could not resolve 'debian.map.fastlydns.net' Could not resolve 'deb.debian.org'
E: Failed to fetch http://deb.debian.org/debian/pool/main/r/rt-tests/rt-tests_2.4-1_arm64.deb  Could not resolve 'debian.map.fastlydns.net' Could not resolve 'deb.debian.org'
E: Unable to fetch some archives, maybe run apt-get update or try with --fix-missing?
```
you should edit `/etc/apt/sources.list` file : 
  
```
sudo nano /etc/apt/sources.list
```

Use a different mirror: Sometimes, the default package mirror.  

**Verify Installation:** After the installation is complete, you can verify that RT-tests are installed by running the cyclictest command. For example:
  
```
cyclictest --help
```
This command should display information about cyclictest options and usage, confirming that RT-tests are installed and ready to use on your Raspberry Pi.   
Once you have RT-tests installed, you can proceed to run real-time tests as needed to evaluate the real-time performance of your system, as previously explained.   

Cyclictest is a popular tool included in the RT-tests suite for measuring the maximum and average latencies of a system. To use cyclictest on your Raspberry Pi with a real-time kernel, follow these steps:    

Open a terminal on your Raspberry Pi.   

Run cyclictest with your desired parameters. Here's an example of how to use it:   
```
sudo cyclictest -t1 -p 80 -i 10000 -l 10000
```
- -t1: Specifies that a single real-time thread should be created.   
- -p 80: Sets the priority of the real-time thread to 80 (adjust this value based on your specific setup).   
- -i 10000: The test will run for 10,000,000,000 nanoseconds (10 seconds).   
- -l 10000: Specifies that 10,000,000,000 nanoseconds (10 seconds) should be the sleep time between iterations.   
Observe the output. You'll see output that includes various latency statistics, such as the maximum latency, minimum latency, and standard deviation. For example:   
```
# /usr/sbin/cyclictest -t1 -p 80 -i 10000 -l 10000
# T: 0 ( 2531) P:80 I:10000 C: 10000 Min:   11 Act:   13 Avg:   13 Max:   53
```
In this example, the test ran for 10 seconds (-i 10000), and the maximum latency observed was 53 microseconds. You can adjust the parameters based on your requirements, such as the duration of the test, thread priority, and sleep time.   

Keep in mind that cyclictest is a basic tool for measuring latency, and you may need to use more advanced tools and analyze the results further to fine-tune your real-time system. The goal is to achieve low and deterministic latencies for your specific real-time application.   

----

## Conclusion
Linux has different kernels tuned for specific purposes such as general desktop computing and IoT devices. The Raspberry Pi OS ships with a kernel tuned for desktop applications. For IoT development, the real-time kernel will provide a more consistent communication with sensors and PWM controlled devices.      


