### Overview

In this quick tutorial we will go through the installation for the Arduino IDE.

### Required experience

* Experience level: beginner 
* Basic computer user level
* Basic programming skills (C/C++)
* Basic soldering skills (recommended)

### Required Hardware


Name         | Picture |
---          |---      |
MCU | Arduino/Genuino or XMC1100 BootKit or XMC4700 RelaxKit |
TLE94112 |<img src="https://github.com/Infineon/Assets/raw/master/Pictures/TLE94112EL_Shield.png" style="max-width:100%;" width="100"> |
a DC Motor | either up to 0.9A, 1.8 A or 3.6A
Pin headers (included with the boards) |
Micro-USB to USB A cable |

### Required Software

* [Segger J-Link](https://www.segger.com/downloads/jlink)
* [Arduino IDE](https://www.arduino.cc/en/main/software)
* XMC-for-Arduino (Installed with Arduino IDE)
* This library (Installed with Arduino IDE)

### Tutorial

#### Software Installation

0. **Install Arduino IDE**. If you are new to Arduino, please [download](https://www.arduino.cc/en/Main/Software) the program and install it first.

1. **Install XMC Board**. The official Arduino boards are already available in the Arduino software, but other third party boards as the Infineon XMC MCU based need to be explicitly included. Follow the instructions in the [link](https://github.com/Infineon/XMC-for-Arduino#installation-instructions) to add the XMC board family to Arduino. 

2. **Install the library**. In the Arduino IDE, go to the menu *Sketch > Include library > Library Manager*. Type **TLE94112** and install the library.

    <img src="img/ard-library-manager.png" width="500">

3. **additional** install additional the Segger J-Link if you use an Infineon mcu


#### Hardware Setup

The TLE94112  need to be stacked on the mcu and due to the pin layout of the headers, this is fail save.
Then, simply connect it to the computer with the USB cable. 

#### Ready To Go!

With everything ready, now we are going to upload and run one of the library examples. 

1. **Select the board**. 

    Once installed, you can select the motor controller board from the menu *Tools > Board:...*. Check out the <a href="Examples"><b>5. Examples</b></a>.

