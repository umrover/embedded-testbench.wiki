## Table of Contents
[About CubeIDE](#About-Cube-IDE)  
[Installation Guide](#Installation-Guide)  
[Navigating CubeIDE](#Navigating-CubeIDE)  

## About CubeIDE  
Similar to the Arduino IDE, STM32CubeIDE allows the user to write, compile, and flash code to the STM32 microcontroller! The IDE is based on the Eclipse
framework and contains the GCC compiler and GDB debugging tool for in program compilation and debugging. The IDE also has flashing functionality for easy
and quick programming of the STM32 microcontroller. The IDE provides a very powerful interface for automatic code generation, allowing the user to initialize an entire module with a few clicks of a button, and have that code show up automatically in the main file. The STM32CubeIDE is available for free at ST Microcontroller's website here: [Cube IDE link](https://www.st.com/en/development-tools/stm32cubeide.html)
 

## Downloading and Installing CubeIDE
   ### Downloading CubeIDE  
   1. Go to this website: [CubeIDE Download Link](https://www.st.com/en/development-tools/stm32cubeide.html) and scroll down to the Get Software box
      ![image](https://user-images.githubusercontent.com/71603173/186998788-2cd78f02-6408-416a-949e-3f8335480d57.png)

   2. Click on "Select Version -> 1.12.1" for the correct OS you are running. For this walkthrough, we will be using the Windows Installer. For MacOS and 
      Linux, follow the necessary steps for the corresponding OS. 
      ![](https://github.com/umrover/embedded-testbench/blob/master/training/nucleo/quick_start/images/cube_install.png)

   3. Click on Accept for the License pop up and the below window should pop up. Put in your name and email address and check the "I have read and 
      understood" box. For this you do not need to use your umich email address, or if you have an account for my.st.com you can login and continue.
      ![image](https://user-images.githubusercontent.com/71603173/186998849-cd76cf4d-0d1b-495e-aa6a-777a31942b99.png)
   
   4. ST will send you a download link for the CubeIDE in an email to the email address you provided. Make sure to check your junk mail folder if the 
      email doesn't arrive within a reasonable amount of time. The email should look like the image below, click "Download now" and a zip folder should 
      begin to download.
      ![image](https://user-images.githubusercontent.com/71603173/186998926-49a876f5-84be-48a0-94d2-7b62cf38170f.png)

   ### Installing CubeIDE
   1. To install CubeIDE, find and open the downloaded zip folder and click on the .exe file within. This should open up the CubeIDE installer which 
      looks like the image below. Make sure to click yes on any pop ups that Windows throws to continue the installation. Click "Next".  
      ![image](https://user-images.githubusercontent.com/71603173/186999002-39bf7f86-36cb-48ef-b13f-42c40551107f.png)
   
   2. Click "I agree" to the terms and conditions page, and choose an installation folder location. Click "Next".   
      ![image](https://user-images.githubusercontent.com/71603173/186999051-ccf57746-3a46-407e-a8f4-92e52259a55c.png)

   3. The "Choose Components" window should pop up, by default both boxes should be checkmarked, leave them be and click "Install".    
      ![image](https://user-images.githubusercontent.com/71603173/186999075-c778a006-7715-49f1-9dff-b415c96e1f4e.png)
   
The installation process should begin and CubeIDE will install all necessary packages. Make sure to click Yes to any Windows security prompts that might show up. This process may take awhile.

Once completed, click "Next", and "Finish". By default a desktop shortcut should have been created, you can click this to launch the STM32CubeIDE.

   ### Launching CubeIDE
   On launching CubeIDE, you will generally be prompted with the window below asking for the workspace directory. It is incredibly important you make 
   sure the correct workspace has been selected prior to launching the application. You may need to change the workspace directory to point towards the 
   local mrover-workspace repository on your computer. Instructions for creating and using the mrover-workspace repository are located in the Software 
   google drive folder, and the readme for the repository.  
   ![image](https://user-images.githubusercontent.com/71603173/186999172-6d44ba77-7d78-447b-9ac3-b1a8cab7f250.png)
  
  
**Congratulations you are ready to begin exploring and developing on the STM32CubeIDE!**
