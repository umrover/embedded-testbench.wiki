# About

This project will get you familiar with more features of a Nucleo, namely the timer. 
By the end of the project you should have an understanding of timers and PWM signals.

Just as a reminder, if you have any questions, feel free to reach out to any
of the ESW leads or members. This project isn't meant to be high-stakes,
so please reach out if you ever get stuck!

# Requirements

If you haven't already, please complete the [LED Project](https://github.com/umrover/embedded-testbench/wiki/Nucleo-LED-Starter-Project) and show it to the ESW lead.

# Instructions

As mentioned earlier, by the end of the project you should be able to drive a servo. This project will also teach some coding practices used for STM32 code. While you are working through the project, keep the following in mind:
* How could you decrease the amount of space or processing power needed for your code?
* How could you document your code so that others can easily read and understand it?
* How could you write your code so that it can easily be adjusted for different pins, different number of servos, etc.?

# Guide

Open up Cube IDE and create a new project called Servo by following the steps in the [Cube IDE New Project Guide](https://github.com/umrover/embedded-testbench/wiki/Cube-IDE-New-Project-Guide).

If the .ioc file is not open already, open it from the Project Explorer located on the left. You should be able to see a graphical interface with the chip on it.

Select the PC0 pin and change it to TIM1_CH1.
On the left side of the .ioc file, under Timers, select Tim1.
Changed Channel1 from “Disable” to “PWM Generation CH1”.

![](https://github.com/umrover/embedded-testbench/blob/master/training/nucleo/quick_start/images/Servo_Timer_Config1.png)


Next, under Config (right below Mode), you can edit the prescaler and counter period, which are used to specify the PWM signal parameters. 

![](https://github.com/umrover/embedded-testbench/blob/master/training/nucleo/quick_start/images/Servo_Timer_Config2.png)

# PWM Overview
