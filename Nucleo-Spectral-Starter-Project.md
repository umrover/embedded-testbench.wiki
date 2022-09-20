# About
This tutorial is intended to get you more familiar with a Nucleo (with STM32F303RE MCU) and the Cube IDE. You will be asked to develop code that can read data from the triad spectroscopy sensor. This is a small board with three light sensors on it.

Just as a reminder, if you have any questions, feel free to reach out to any of the ESW leads or members. This project isn't meant to be high-stakes, so please reach out if you ever get stuck!

# Instructions

# What is a spectral sensor?
A spectral sensor is a sensor used in the Science mission to collect data for spectroscopy. It can help determine spectral lines, which can identify the presence of specific elements in a sample. Check it out

![image](https://user-images.githubusercontent.com/77934980/191383497-f4c4dbb4-1489-42fe-bc95-0f503f1d2e43.png)

We mostly care about 4 pins on the left:
* SCL: The clock that times when data is sent
* SDA: The line that sends data
* 3V3: 3.3 Volts for powering the sensor
* GND: Ground for electricity

We want to get data from the sensor and send it to our microcontroller, the STM32 Nucleo.

![image](https://user-images.githubusercontent.com/77934980/191384119-eedac6dd-7ad5-48bf-8741-a0c1596bf4b0.png)

