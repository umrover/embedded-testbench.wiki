# About

This tutorial is intended to get you more familiar with a nucleo 
(with STM32F303RE MCU) and the Cube IDE. 
You will be asked to develop code such that the LED on the nucleo
will light up whenever the nucleo’s button is pressed down.

Just as a reminder, if you have any questions, feel free to reach out to any
of the ESW leads or members. This tutorial isn't meant to be high-stakes,
so please reach out if you ever get stuck!

# Requirements

We suggest that you look through the [Intro](https://github.com/umrover/embedded-testbench/wiki/Nucleo-Intro), [Cube IDE Install Guide](https://github.com/umrover/embedded-testbench/wiki/Nucleo-Cube-IDE-Install-Guide), and the [Cube IDE New Project Guide](https://github.com/umrover/embedded-testbench/wiki/Cube-IDE-New-Project-Guide) pages before doing this new project. You may also be interested in checking out the [Quick Start](https://github.com/umrover/embedded-testbench/wiki/Nucleo-Quick-Start) page to learn more about Nucleos.

# Tutorial Part 1

Open up Cube IDE and create a new project called tutorial by following the steps in the [Cube IDE New Project Guide](https://github.com/umrover/embedded-testbench/wiki/Cube-IDE-New-Project-Guide).

When creating a new project, the pins are not configured by default. This matters because on the Nucleo, the button and the LED are already connected to a particular pin so we need to change the pin's functionality if we want to use it. In order to determine which pins are connected to the button and the LED, one can visit [this](https://os.mbed.com/platforms/ST-Nucleo-F303RE/) page.

On this page, you will find some pinouts. Based on the pinout, you should be able to tell that the button is connected to pin PC13 and that the LED is connected to PA5.

![image](https://user-images.githubusercontent.com/71603173/187024871-c22edfd3-2b5b-474c-9d74-c258e3fecd1c.png)

![image](https://user-images.githubusercontent.com/71603173/187024884-c9c6705a-4810-4b48-ba08-541d343f9c95.png)

Head back to the Cube IDE and if the .ioc file is not open already, open it from the Project Explorer located on the left. You should be able to see a graphical interface with the chip on it.

![image](https://user-images.githubusercontent.com/71603173/187025002-c1fa3c55-ab5c-4f1e-8c72-e129c777fb35.png)

The first thing we want to do is set PC13 pin (which is connected to the push button) to be a GPIO input. This means that the pin will be set so that we can choose to read digital input in our code. Reading digital input means that we can read 3.3V as high (logic 1) and read 0V as low (logic 0). This is relevant because this means that we can be able to tell if the push button is pressed down or released.

On the graphical interface (also called the .ioc file), locate PC13 and click on it. Then select GPIO_Input to change its configuration.

![image](https://user-images.githubusercontent.com/71603173/187025088-8a04c257-dba0-4e08-a9c4-71c91a15f997.png)

The next thing we want to do is set PA5 (which is connected to the LED) to be a GPIO output. This means that we will be able to make the pin either be set to 3.3V (high) or 0V (low). By default, the pin starts off as low.

On the .ioc file, locate PA15 and click on it. Select GPIO_Output to change its configuration. You may need to scroll down a bit. Note that the pin may already be set to GPIO_Output by default, so you may choose to not do anything new.

![image](https://user-images.githubusercontent.com/71603173/187025293-8a33787e-d418-403d-bcd9-f4712445e639.png)

Make sure to save your changes by saving the file. Either run the keyboard shortcut Ctrl + S on your keyboard or click on File -> Save.

You will then see a window asking if you want to generate Code. Click Yes.

![image](https://user-images.githubusercontent.com/71603173/187025508-5da30153-7112-4d8b-8d9e-7dcd5afe1576.png)

You may also see a window asking about opening the associated perspective. Click Yes.

![image](https://user-images.githubusercontent.com/71603173/187025545-51bc7c08-041a-4a66-80dc-881a238e9407.png)

## Useful Resources
You may or may not need all of these links.

[Board Reference Manual](https://usermanual.wiki/Pdf/stm32f303referencemanualdatasheetenDM00043574.861577074/view)
[Chip Datasheet](https://www.st.com/resource/en/datasheet/stm32f303re.pdf)
[Hal-Driver](https://www.st.com/resource/en/user_manual/dm00122016-description-of-stm32f3-hal-and-low-layer-drivers-stmicroelectronics.pdf)
[Pinout](https://os.mbed.com/platforms/ST-Nucleo-F303RE/)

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
put it right after `USER CODE BEGIN 3`.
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
