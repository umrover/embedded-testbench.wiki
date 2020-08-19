### About
The purpose of this tutorial is to guide you through being able to get readings from the ADXL343 accelerometer over the I2C bus on a beaglebone black.

### Hardware
* Beaglebone black/green \
* ADXL343 accelerometer \
* At least 4 solid core male-female wires \
* 1 USB A to mini B cable

### Software
Any IDE or code editor, we recommend using [visual studio code](https://code.visualstudio.com/)\
Language: \
Python \
[Helpful Documentation](https://www.w3schools.com/python/python_intro.asp)

### Data Sheets and Pinouts
[Beaglebone Black Pinout](https://www.google.com/search?q=beaglebone+black+pinout&sxsrf=ALeKk02QRsxIo06SV5Ep-ocRTpHs2mgQ5w:1595991930614&tbm=isch&source=iu&ictx=1&fir=khtMprSXptDN-M%252CIBpEu8okEV--2M%252C_&vet=1&usg=AI4_-kS1vYlJ1hCaaRAbs16nps1b1yGi2A&sa=X&ved=2ahUKEwi6o9qgvfHqAhWYPM0KHabxDxkQ9QEwAHoECAoQIg&biw=958&bih=955#imgrc=khtMprSXptDN-M) \
[Adxl343 accelerometer datasheet](https://www.analog.com/media/en/technical-documentation/data-sheets/ADXL343.pdf)

#### What is a Beaglebone?
A Beaglebone is essentially a mini computer. It has a processor, ram, memory, and runs an operating system. The operating system we use is Debian, a linux distribution. Using this mini computer, we can run devices such as science sensors, GPS’s, and the accelerometer you are about to hook up.
#### What is an accelerometer?
The ADXL343 is a digital accelerometer that you’ll be using today. This device measures acceleration in all the x, y and z axes and sends this data via a serial line using the I2C communication protocol.
#### What is I2C?
I2C offers two-way communication between a device such as the ADXL343 (slave) and the Beaglebone (master). Notice the SDA (Serial Data) and SCL (Serial Clock) pins on both the accelerometer and the beaglebone. \
I2C relies on the clock line (SCL) to keep time between the devices connected so that they can communicate at the same rate. The data line (SDA) is a shared data line between the devices. \
Each enabled with I2C also has an address. Try to find the address for the adxl343 accelerometer in the documentation sheet. \
[More on I2C](https://learn.sparkfun.com/tutorials/i2c/all)
#### What is SMBUS
SMBUS is a Python library used for reading and writing data using the I2C protocol. These [functions](http://wiki.erazor-zone.de/wiki:linux:python:smbus:doc) will usually run on the master device in order to read data from a slave(s) and to write commands to them. You will be using them to activate the accelerometer and retrieve data from it.
### Wiring and Set up
Pin 2: The GND (ground) cable is your negative power terminal. \
Pin 8: The VIN (voltage in) cable is your positive power terminal. \
Pin 19: The SDA (serial data) cable is your data communication cable. \
Pin 20: The SCL (serial clock) cable is your clock cable. \
Refer to the following wiring diagram: \
![picture](https://github.com/umrover/embedded-testbench/blob/accel_on_beaglebone/training/accel_on_beaglebone/pics/Beaglebone_black_pinout.PNG)


### Starter code

#### What is a register?

#### What is an I2C address?

#### What is LSB and MSB?

#### How do I read from a register?

### Testing

### Debugging

### Congratulations!
