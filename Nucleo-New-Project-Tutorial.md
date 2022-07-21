### About
This should be a relatively quick tutorial that will teach you how to make a new project for your STM32F303RE nucleo board that you will be developing on.

### Hardware
* Nucleo STM32F303RE\
![picture](https://www.distrelec.biz/Web/WebShopImages/landscape_large/23/3f/st-nucleo-30009233f.jpg)

### Software
You will need to have cubeIDE installed for this :)\
If you don't have it install yet, please see [this](https://github.com/umrover/embedded-testbench/wiki/Nucleo-Cube-IDE-Install-Guide) install guide

### Guide
First in the top left go to file->New->STM32 Project\
![picture](https://i.imgur.com/kPDD3T1.png)

You will be prompted with the following window:\
![picture](https://i.imgur.com/5k9G3jV.png)
At the top Select the "Board Selector" Option:\
![picture](https://i.imgur.com/dNN910K.png)

Then on the left, in the search bar, type "F303RE":\
![picture](https://i.imgur.com/gITQXu4.png)

There should only be one option in the "Boards List" Section, click that and press "Next":\
![picture](https://i.imgur.com/D1UwIRH.png)

Now you will be prompted with the following window:\
![picture](https://i.imgur.com/NvWeXCQ.png)

Here you can name your project whatever you want, but if you are just starting you can call it "Tutorial Project".  Leave everything else as default and click Finish.

You will then be prompted with this dialogue asking if you want to initialize all peripherals with their default Mode, Select No.\
![picture](https://i.imgur.com/vjFfvgG.png)

Once your project loads in you will have to generate code to get the main.c file and HAL drivers downloaded.  You can do that by either pressing `alt+k` or by going up to project and clicking generate code.\
![picture](https://i.imgur.com/S7VGIrB.png)

**Congrats! You have successfully created a new project in Cube IDE!**


