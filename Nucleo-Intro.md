## Table of Contents
[About](#about) \
[Uses in MROVER](#Uses-in-MROVER) \

### About
The Nucleo is a development board for the STM32 series microcontrollers manufactured by ST Microelectronics. The STM32 microcontrollers are based on the 32-bit ARM Cortex -M architecture combining high performance and low power for great digital signal processing, real time capabilities, connectivity, etc. The Nucleos generally retail at an incredibly cheap $10.  

Now with the boring specifications out of the way, the best way to think about what a Nucleo board is to think of it as a more powerful Arduino.   
The Nucleo has more capabilities than an Arduino (having more I2C busses, being able to do quadrature decoding, having more timers, able to do real-time applications, etc.) but has none of the benefits of something even more powerful like a Raspberry Pi or Beaglebone. The Nucleo is not able to run large applications like Operating Systems like Linux (both the Pi and Beaglebone can), but can run most of our low-level control loops and device drivers that we use on rover.  

### Uses in MROVER
The use of Nucleos are actually a recent development in the history of MROVER. Previously we would use stuff like Beaglebones, or Arduinos to accomplish much of what we needed to do on MROVER. However after a recent project involving the use of Nucleos for driving a motor, we realized that the Nucleos could be used to phase out the more costly Beaglebones and the weak performance of the Arduinos.   

Applications that use Nucleos on rover include:  
- RA motor control software
- RA solenoid control
- SA motor control software
- ISH instrumentation control