### About
This should be a relatively quick tutorial that will teach you how to make a new project for your STM32F303RE nucleo board that you will be developing on.

### Hardware
* Nucleo STM32F303RE

![picture](https://www.distrelec.biz/Web/WebShopImages/landscape_large/23/3f/st-nucleo-30009233f.jpg)

### Software
You will need to have cubeIDE installed for this.

If you don't have it install yet, please see [this](https://github.com/umrover/embedded-testbench/wiki/Nucleo-Cube-IDE-Install-Guide) install guide

### Guide
Open up STM32CubeIDE. 

![image](https://user-images.githubusercontent.com/71603173/186999672-3fe83c5c-db96-4435-b645-04ee23952598.png)

Then, select your desired workspace and click Launch (the default is fine for now).

![image](https://user-images.githubusercontent.com/71603173/186999707-e8a45808-e55b-4859-a797-41e1fe225b05.png)


First in the top left go to file->New->STM32 Project.

![image](https://user-images.githubusercontent.com/71603173/186999816-2f289e9c-ebd2-4c3b-ae86-8a29d061ab75.png)

You may experience some lag after the previous step. Eventually, you will be prompted with the following window:

![image](https://user-images.githubusercontent.com/71603173/186999915-d8197e0a-cf00-43e0-a8ce-7c13c3039615.png)

At the top, select the "Board Selector" Option.
Then on the left, in the text box next to Commercial Part Number, type "F303RE".
There should only be one option in the "Boards List" Section, click that and press "Next":

![image](https://user-images.githubusercontent.com/71603173/187000029-9d2cd4f3-c0ed-4dbe-8636-5dea1a1c1054.png)

Now you will be prompted with the following window:

![image](https://user-images.githubusercontent.com/71603173/187000137-4465eb7f-d7b6-4ec2-8986-57e7c16f9a14.png)

Here you can name your project whatever you want, but we can just call it "tutorial".  Leave everything else as default and click Finish.

You will then be prompted with this dialogue asking if you want to initialize all peripherals with their default Mode, Select No.

![image](https://user-images.githubusercontent.com/71603173/187000203-c4e3f20e-6fae-453d-84a0-6355ba955674.png)

It may also ask about changing perspective. Here, it comes down to preference, but you can just click Yes.

![image](https://user-images.githubusercontent.com/71603173/187000255-967961b9-7b45-4d6f-b0ca-4bb18dbb7210.png)

You should now see the following screen, which means that you have successfully created the project! Notice the graphical interface of the chip on the right (which we may call the .ioc file) and the files on the left that fall under the tutorial project (most importantly, Src/main.c and tutorial.ioc).
Cool things to know is the graphical interface is used to make changes to the chip settings. If changes are made, then once the project is saved, code will be auto-generated for the user. The main.c file is where you will want to write your code. 

![image](https://user-images.githubusercontent.com/71603173/187000579-18856eed-e151-4cc7-a5d3-f419b2eff41e.png)

**Congrats! You have successfully created a new project in Cube IDE!**


