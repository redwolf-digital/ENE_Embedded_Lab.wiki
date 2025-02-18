# BEFORE START
Before starting, it is important to note that firmware development for most embedded devices is generally done using C or C++ and does not typically support high-level languages such as Python or Java. Therefore, learners are required to have a basic understanding of C and/or C++ beforehand. For those whose foundation is not strong enough, recommended learning resources can be found at:</br></br>
[W3schools - C Tutorial](https://www.w3schools.com/c/)
</br></br>

for about software, it is necessary to install the following programs:
* [STM32CubeIDE 1.16.0 or above](https://www.st.com/en/development-tools/stm32cubeide.html)

    - installer size : 1.04 GB
    - required free space on disk around ***6GB***
    
</br>

and some hardware:
* Any STM32 Develop board
* ST-Link debugger V2 or above (*optional*)
</br>

> [!WARNING]  
> debugger request if your develop board is not included or built-in debugger

# How to install STM32CubeIDE
### 1. Prepare the installer
Download software from offical [website](https://www.st.com/en/development-tools/stm32cubeide.html)</br></br>

![](https://github.com/redwolf-digital/ENE_Embedded_Lab/blob/main/image/wiki/Install_0000.png)

</br></br>
and download according to the OS you are using.
</br></br>

![](https://github.com/redwolf-digital/ENE_Embedded_Lab/blob/main/image/wiki/Install_0001.png)

</br></br>
After accepting the terms of use, for those who do not have an ST account yet, please register first. You can use either your personal email or your university email.
</br></br>

![](https://github.com/redwolf-digital/ENE_Embedded_Lab/blob/main/image/wiki/Install_0002.png)

</br></br>
After this, STMicroelectronics will send a download link for the program to the email you registered with.
</br></br>

![](https://github.com/redwolf-digital/ENE_Embedded_Lab/blob/main/image/wiki/Install_0003.png)

</br></br>

> [!CAUTION]
> **MyST Account** is required to download services within the STM32CubeIDE program. Therefore, you need to register for it.

### 2. Install
After opening the installation file, click ```Next``` continuously until you reach the installation location selection page. Choose the drive where you want to install the program.

> [!TIP]
> However, based on my experience, I recommend installing it on Drive C to avoid driver issues. But if there is not enough space, it’s OK for other locations.

</br></br>

![](https://github.com/redwolf-digital/ENE_Embedded_Lab/blob/main/image/wiki/Install_0004.png)

</br></br>
In the check box, make sure the ```ST-Link Driver``` option is selected. After that, you can click ```Install``` to proceed..
</br></br>

![](https://github.com/redwolf-digital/ENE_Embedded_Lab/blob/main/image/wiki/Install_0005.png)

### One more thing
After you open the **STM32CubeIDE** program, it will ask where you want to use the workspace to save your projects.</br></br>
By default, the workspace will be located at ```C:\Users\<YOUR_USER>\Documents\STMworkspace``` You can choose to change it or leave it as is. Once you've finished setting it up, click the Launch button. If you don't want this page to appear again, check the box labeled ```Use this as the default and do not ask again```
</br></br>

![](https://github.com/redwolf-digital/ENE_Embedded_Lab/blob/main/image/wiki/initIDE_0000.png)

# About F411
ST Microelectronics is one of the companies that manufactures microcontrollers, similar to others like Microchip/Atmel (PIC, Atmega), NXP, Texas Instruments, or Analog Devices (DSP). It is widely popular in the industrial sector. ST also offers a variety of ARM-based controllers in different series, including general-purpose, high-performance, and low-power models.</br></br>

![](https://github.com/redwolf-digital/ENE_Embedded_Lab/blob/main/image/wiki/STM32port.png)</br></br>

In this class, we will focus on the STM32F411, an ARM-based microcontroller with a main CPU that features the ***Arm® Cortex®-M4 with Floating-Point Unit (FPU)***. When compared to the specifications of the Arduino Uno (Atmega328p), the comparison is as follows:

|| **STM32F411** | **STM32F103** | **Arduino uno (Atmega328p)** |
|:-- | :-: | :-: | :-: |
| Processor | 	ARM Cortex-M4</br>(32-bit) | ARM Cortex-M3</br>(32-bit) | AVR RISC</br>(8-bit) |
| Max clock speed | 100 MHz | 72 MHz | 16 MHz |
| RAM | 128 KB | 20 KB | 2 KB |
| FLASH | 512 KB| 64 KB | 32 KB |
| FPU | ✅ | ❌ | ❌ |
| DMA | ✅ </br> 12 channels | ✅ </br> 7 channels | ❌ |
| UART/USART | 4 | 5 | 1 |
| SPI | 3 | 2 | 1 |
| I2C | 3 |  2 |1 |
| Timers | 14 | 11 | 3 |
| ADC | 1 Core (12 bit) </br> 16 channels | 2 Core (12 bit) </br> 16 channels | 1 Core (10 bit) </br> 6 channels |
| GPIO | 50 | 37 | 23 |
| USB | 1 </br> OTG Full speed | 1 </br> Full speed | ❌ |
| CAN | 1 | 1 | ❌ |
| SDIO | 1 | ❌ | ❌ |
| RTC | 1 | 1 | 1 |
| Analog comparator | ❌ | ❌ | 1 |
| WDT | 1 | 1 | 1 |
| Crypto/CRC | 1 | 1 | ❌ |

</br>

### Software over view

![](https://github.com/redwolf-digital/ENE_Embedded_Lab/blob/main/image/wiki/software_0000.png)

1. tools bar
2. Project explorer
3. Text editer workspace
4. Debug console
</br>

### create first project

**STEP 1:**
```
File > New > STM32 Project
```
</br>

![](https://github.com/redwolf-digital/ENE_Embedded_Lab/blob/main/image/wiki/software_0001.png)

</br>

**STEP 2:**</br>
After the program displays this pop-up, select the microcontroller model that matches the one you are using. In this case, it is the ```STM32F144ECU6```. Enter this in the ```Commercial part number``` select and then click ```Next```
</br></br>

![](https://github.com/redwolf-digital/ENE_Embedded_Lab/blob/main/image/wiki/software_0002.png)

> [!NOTE]  
> If you are not logged in, the program will prompt you to log in to download the services and libraries for the specific chip. Please log in to complete the process.

</br>

**STEP 3:**</br>
In this step, name your project as desired and click ```Finish``` In this case, the project will be named ```FirstProject```.
</br></br>

![](https://github.com/redwolf-digital/ENE_Embedded_Lab/blob/main/image/wiki/software_0003.png)

</br>

> [!NOTE]  
> If a pop-up regarding the terms of use appears, don't worry. Simply click "Accept" to proceed.

</br>

**DONE**</br>

![](https://github.com/redwolf-digital/ENE_Embedded_Lab/blob/main/image/wiki/software_0006.png)

### Clock structure and config