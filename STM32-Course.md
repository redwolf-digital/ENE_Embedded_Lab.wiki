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

## how to install STM32CubeIDE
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
