### About
The purpose of this tutorial is to guide you through being able to get readings from the ADXL343 accelerometer over the I2C bus. By the end of the tutorial you will be able to print data from the accelerometer in m/s^2 to the serial monitor in this format: `x: <x value> y: <y value> z: <z value>`

### What You Will Need
#### Hardware
- Arduino Uno 

![picture](https://github.com/umrover/embedded-testbench/blob/tutorials/arduino_tutorial/arduino_images/arduino.png)
- ADXL343 accelerometer 

![picture](https://github.com/umrover/embedded-testbench/blob/tutorials/arduino_tutorial/arduino_images/ADXL343.png)
- Usb cable A to B cable
- Jumper wires

#### Software
For this tutorial you will need to download the Arduino IDE. You can download the it from [this](https://www.arduino.cc/en/main/software) page. \
The language used to write code for arduinos is Arduino C. It is pretty similar to C++. [This](https://www.tutorialspoint.com/arduino/index.htm) page has a tutorial about Arduinos in general, but also has a good section about the Arduino Language.

### Important Definitions
#### What is an Arduino?
The Arduino Board itself is a blue circuit board, the size of a credit card (but they also have models in other sizes). It has two rows of connectors (the 'headers'), a power connector and a USB connector. The brain of the board is an Atmel microcontroller. It's like a really small, very low power 'computer'. (It only has 32KB of storage, 2KB of RAM, and the 8-bit processor runs at only 16MHz.) The pins of the processor connect to the headers, and you can connect them to virtually anything you can imagine. You just need to write some lines of code to control them. 

#### What is an Accelerometer?
An accelerometer is an electromechanical device used to measure acceleration forces. The ADXL343 can be used to measure the acceleration in the x, y, and z directions. 

#### What is I2C?
I2C is a popular communication protocol that allows one or more master devices to communicate with up to slave devices to either tell them what to do or to receive data from them. 
I2C consists of two signals, SCL and SDA. SCL is the clock signal and SDA is the data signal. \
In this tutorial the Arduino will be the master device and the accelerometer will be the slave device. 

### Set up
#### Wiring up the adxl343 sensor
![picture](https://github.com/umrover/embedded-testbench/blob/tutorials/arduino_tutorial/arduino_images/wiring.png)

As you can see in the diagram, there are four connections between the arduino and the adxl343 sensor: Ground, power, SDA, and SCL.

#### Configuring the IDE 
- Once you have connected the arduino to your computer, make sure you set the correct board by going to tools -> board, and then selecting “Arduino Uno”
- Go to tools -> port and make sure COMX is selected, where X is an integer
- You will also need to add the accelerometer library. The source code for it can be found [here](https://github.com/adafruit/Adafruit_ADXL343) on github. You can download the ZIP and add the library this way or add it through the Library Manager in the IDE. Go to sketch -> include libraries -> manage libraries and type ADXL343 into the search bar. Click install on the library that shows up. 

### Coding
Create a local copy of the embedded-testbench repo on your machine's desktop. \
`$ cd ~/Desktop` \
`$ git clone https://github.com/umrover/embedded-testbench.git` \
Checkout to the tutorials branch \
`$ git checkout tutorials` \
Create your own branch of the repo from the tutorials branch \
`$ git checkout -b <branch name>` where < branch name > is < your name >-tutorials \
Open up the arduino_tutorial folder in the embedded-testbench folder on your desktop. \
Click on the accel.ino skeleton file, and now you're ready to start coding. \
The rest of the instructions will be found in the starter accel.ino file. \
I recommend looking at the [example files](https://github.com/adafruit/Adafruit_ADXL343/tree/master/examples) found the in ADXL343 library as a reference (especially the sensortest one). Also be sure to checkout the [.h](https://github.com/adafruit/Adafruit_ADXL343/blob/master/Adafruit_ADXL343.h) and [.cpp](https://github.com/adafruit/Adafruit_ADXL343/blob/master/Adafruit_ADXL343.cpp) files in the library. \
You can verify code syntax by pressing the check mark button in the upper lefthand corner of the IDE to compile your code. 

### Upon Completion 
Contact Carmen upon completion. We will either try to get the relevant hardware out to you for testing, or run/debug your code with you on our hardware over google hangouts. 




