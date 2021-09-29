## About

This tutorial is intended to get you more familiar with a nucleo 
(with STM32F303RE MCU) and the Cube IDE. 
You will be asked to develop code such that the LED on the nucleo
will light up whenever the nucleo’s button is pressed down.

Just as a reminder, if you have any questions, feel free to reach out to any
of the ESW leads or members. This tutorial isn't meant to be high-stakes,
so please reach out if you ever get stuck!

## Requirements

We suggest that you look through the Intro and Install Cube 
IDE page before doing this tutorial.

## Hardware

STM32 Nucleo-64 Development Board with STM32F303RE MCU

## Software

Cube IDE (see Install Cube IDE page)

Language: C [Helpful Documentation](https://www.w3schools.in/c-tutorial/intro/)

## Useful Resources
You may or may not need all of these links.

[Board Reference Manual](https://usermanual.wiki/Pdf/stm32f303referencemanualdatasheetenDM00043574.861577074/view)

[Chip Datasheet](https://www.st.com/resource/en/datasheet/stm32f303re.pdf)

[Hal-Driver](https://www.st.com/resource/en/user_manual/dm00122016-description-of-stm32f3-hal-and-low-layer-drivers-stmicroelectronics.pdf)

[Pinout](https://os.mbed.com/platforms/ST-Nucleo-F303RE/)

## Starter Code

In order to first get started, you’ll need to first start a new project and get all the starter code. 
Please refer to the Cube IDE New Project Guide page and follow the instructions to create a new project.

## Getting used to Cube IDE

Before jumping straight into the project, you'll need to know what you'll first need
to get used to Cube IDE. 
So, for starters, you're going to need to know which files to be working on.

For most projects, you'll be working with the .ioc and the main.c files. 
These files can be accessed in the Project Explorer, as seen in the following image.

![alt text](https://i.imgur.com/1cJE0NQ.png)

For the .ioc file, you'll need to configure the pins that are relevant to what you are working on.

For the main.c file, you'll also need to know where to write all your code.

A good rule of thumb is to only put your code in between where it says 
`USER CODE BEGIN` and `USER CODE END`.
This is necessary because otherwise, the automatic code generation from the Cube IDE
will overwrite and delete your code.

Other than that, there are some other guidelines on where to write your code.
As for where to initialize your variables, you can first declare them right after `USER CODE BEGIN PV`
and then later initialize them in the main function right after where it says `USER CODE BEGIN Init`.
See below for where to put the code.

![alt text](https://i.imgur.com/ivjVPh3.png)

As for where to write the loop code, you should put it inside the `while (1)` loop and 
put it write after `USER CODE BEGIN 3`.
See below for where to put the code.

![alt text](https://i.imgur.com/2iirVfH.png)

Now that you know all of this, you can get started working on the code!
If you have any questions or if you get stuck anywhere, be sure to reach out to any of the sub-team leads or members for help!

# Instructions
As mentioned earlier, the goal is to make sure that the button is able to activate the LED. 

Here are some questions to get you started:

* Which pin is linked to the button and which pin is linked to the LED?
* Are those pins activated on the .ioc file?
* Have you looked through the HAL drivers to see how to read from and write to pins?
* Do you know which pins have to be read from and which pins need to be written to?
* Do you know what to write to the pin that needs to be written to?

If you need help understanding what pins are and what it means to read from or write to them, try
looking into what GPIO or I/O pins are. 

This [link](https://medium.com/vicara-hardware-university/stm32-guide-gpio-and-buttons-8303e6c8cb44)
may also be very useful to you.

If you have questions, please feel free to ask any of the sub-team leads or even the members.

# Testing
Build and run your program.

In order to build and run your program, first start by saving the .ioc file and main.c files you worked on (the Ctrl + S shortcut should suffice).
This is to ensure that code generation has been done.

Then, on the top, navigate to Project, and then click Build Project. See below for what to click on.

![alt text](https://i.imgur.com/CNQBsj0.png)

You can also click Build All (and when doing this, you can instead
use the Ctrl + B shortcut). 

After you have built the project, then, on the top, navigate to Run and click Run. See below for what to click on.

![alt text](https://i.imgur.com/xgBWBzI.png)

Now, the program should be running.

Now press down on the button and see if the LED properly lights up.

If you need help debugging, feel free to ask any of the sub-team leads or any of the other members.
