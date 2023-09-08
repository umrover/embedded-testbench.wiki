# About

This project will get you familiar with more features of a Nucleo, namely the ADC (analog to digital converter). 
By the end of the project you should have an understanding of ADCs and why they are necessary. You will be using a potentiometer to gain a better understanding of what is happening.

Just as a reminder, if you have any questions, feel free to reach out to any
of the ESW leads or members. This project isn't meant to be high-stakes, so please reach out if you ever get stuck!

# Requirements

If you haven't already, please complete 
* [LED Project](https://github.com/umrover/embedded-testbench/wiki/Nucleo-LED-Starter-Project) 
* [Servo Project](https://github.com/umrover/embedded-testbench/wiki/Nucleo-Servo-Starter-Project) 

and show them to the ESW lead.

# Instructions

As mentioned earlier, by the end of the project you should be able to use an ADC that can read values from a potentiometer. This project will also teach some coding practices used for STM32 code. While you are working through the project, keep the following in mind:
* How could you decrease the amount of space or processing power needed for your code?
* How could you document your code so that others can easily read and understand it?
* How could you write your code so that it can easily be adjusted for different pins, different number of devices using the ADC, etc.?

# Guide
## Setting up the project
Open up Cube IDE and create a new project called Potentiometer by following the steps in the [Cube IDE New Project Guide](https://github.com/umrover/embedded-testbench/wiki/Cube-IDE-New-Project-Guide).

If the .ioc file is not open already, open it from the Project Explorer located on the left. You should be able to see a graphical interface with the chip on it.

Select PA0 and set it to ADC1_IN1.
On the menu to the left, under Analog, select ADC1.
Change IN1 from "Disable" to "IN1 Single-ended".

Leave parameter settings as the default.

## ADC Overview

Many sensor signals are analog, but in order for software to be able to analyze and use the values, they must first be converted to digital signals. 
ADC's can have different sampling frequencies and errors. However, no matter how good and ADC is, there will always be some error because an analog signal is continuous while digital signals can only be discrete values. The sampling frequency can be changed by the parameters in the .ioc.

## Code

Create a header file for the ADC. An ADC object should have:
* A pointer to a ADC_HandleTypeDef
* 