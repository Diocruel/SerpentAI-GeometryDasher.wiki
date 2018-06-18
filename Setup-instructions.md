This page contains the install instructions for running our project locally on Windows. Since all our group members are Windows users, this guide has only been tested by Windows users. These instructions are based on the install instructions for windows by [SerpentAI](https://github.com/SerpentAI/SerpentAI/wiki/Windows-Installation-Guide), however these are incomplete to get our project running and there were missing libraries for SerpentAI itself. Feel free to try to follow the official instructions instead, but be sure to check this page to see if you missed anything.

SerpentAI should also work on Mac and Linux, though you will still need the same prerequisites, so be sure to find those for your platform. You can find detailed instructions at this link for [macOS](https://github.com/SerpentAI/SerpentAI/wiki/Linux-Installation-Guide) and this link for [Linux](https://github.com/SerpentAI/SerpentAI/wiki/Linux-Installation-Guide).

***

# Requirements

* Windows 7 or above
* A 64-bit system
* 15GB of free space (if you wanna install the Visual Studio build tools the easy way)
* Steam
* Geometry Dash on [Steam](https://store.steampowered.com/app/322170/Geometry_Dash/)

# Prerequisites
There are a number of programs and tools that need to be installed to get started. First and foremost, we will use Anaconda for library and environment management. You can follow the instructions at the [Anaconda website](https://conda.io/docs/user-guide/install/windows.html) for the Windows installation. Be sure to test that you can use the anaconda command window and that the conda commands work.

Next, you will Microsoft visual build tools of version 2015 or above. The easiest way to get these is to install the latest version of Microsoft Visual Studio IDE from [here](https://www.visualstudio.com/), however this does take 11GB of space. Another option is installing the building tools manually from [here](https://www.microsoft.com/en-us/download/details.aspx?id=48159), however this does not always seem to work. Be sure to restart after installation.

Then, SerpentAI uses the Redis framework as memory buffer for capturing frames from the game. Redis for Windows is discontinued, but a working version can still be found [here](https://github.com/rgl/redis/downloads). Get the latest 64-bit version. 

Lastly, be sure to have working version of Geometry Dash. We used the Steam version that is available for just 4 bucks [here](https://store.steampowered.com/app/322170/Geometry_Dash/). You could also try to get another version to work, but the network is trained on the Steam version. SerpentAI also direct window capture and browser capture, but you will have to setup the game plugin of the game for that created by SerpentAI. More information can be found [here](https://github.com/SerpentAI/SerpentAI/wiki/The-Serpent.AI-Hello-World).

***

# SerpentAI installation 
Installing Serpent AI should be a piece of cake after having installed all prerequisites. Open a new anaconda command prompt with administrator rights and create a new conda python 3.6 environment for our project with:

`conda create --name serpent python=3.6`  ('serpent' can be replaced with another name),

SerpentAI has a setup command. This command will install most of the required libraries for SerpentAI and create a basic folder containing all files needed for a SerpentAI project, however this repo already contains the later. So instead we will run the setup command on a junk folder and later download and unpack this repository. Create and move to the junk folder by:

`mkdir SerpentAI && cd SerpentAI` and activate the environment:
`activate serpent`

We can now use pip to install SerpentAI for us by

`pip install SerpentAI`

After SerpentAI is installed we will run the SerpentAI setup, this should now work without any errors, if you get any be sure to read them and see if you are missing anything, such as the Visual Studio build tools. The command is simply:

`serpent setup`

Now we found that after all this, SerpentAI is still missing a library. This can be installed manually by pip:

`pip install pypiwin32`

SerpentAI should now work by itself. In order to run a project you will need to install the additional libraries listed in the next section. (Yeah! for Python libraries) You can remove the SerpentAI folder as our repo contains all the files.

*** 

# Additional libraries 
We use additional libraries for key recognition, audio recording and machine learning. Please install everything below so you can start running the project

## keyboard
Keyboard is a small Python Library for everything that has to do with Keyboard key presses. We use this to create training data for our machine learning project. Install by:

`pip install keyboard`

## Music libraries
Download [PyAudio recorder for speakers](https://github.com/intxcc/pyaudio_portaudio/releases/download/1.1/PyAudio-0.2.11-cp36-cp36m-win_amd64.whl) 

`pip install PyAudio-0.2.11-cp36-cp36m-win_amd64.whl`

Pydub was used for processing audio as if it was an array

`pip install pydub`

## Machine learning libraries

In order to train a CNN we need to machine learning libraries, which are easily installed. A choice has to be made if you want to use the CPU or GPU to train the network. If you want to use the GPU start by installing the drivers in the following section.

#### Tensorflow GPU Dependencies (Optional)

You only need to install the following dependencies if:

* Your game agents will leverage deep neural networks like CNNs and RNNs and you want to get top performance from Tensorflow

AND

* You have an NVIDIA GPU that supports CUDA 3.0+ (Generally the GTX 600 series and up)

##### CUDA

1. Make an account on [https://developer.nvidia.com/](https://developer.nvidia.com/) or log in
2. Visit [https://developer.nvidia.com/cuda-downloads](https://developer.nvidia.com/cuda-downloads)
3. Select _Windows_, _x68_64_, _10_, _exe (local)_ and download the installer for version 9.0
4. Run the graphical installer. If you get a warning about drivers, select _Custom Install_ and untick the drivers option.
5. Add _C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\v9.0\bin_ and _C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\v9.0\libnvpp_ to your %PATH% environment variable

You can test your CUDA installation by opening an Anaconda Prompt and executing `nvcc --version` and check if it is version 9.0.

##### cuDNN

1. Make an account on [https://developer.nvidia.com/](https://developer.nvidia.com/) or log in
2. Visit [https://developer.nvidia.com/rdp/cudnn-download](https://developer.nvidia.com/rdp/cudnn-download)
3. Download _cuDNN v7.x Library for Windows 10_
4. Extract _bin_, _include_ and _lib_ inside the ZIP archive to the CUDA installation path equivalent (like _C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\v9.0_)
5. Make sure _.DLL_ is included in your %PATHEXT% environment variable

#### Install libraries

In order to install the necessary dependencies you only have to run the following command from which you can select if you want to use the CPU or GPU.

`serpent setup ml`

## Kivy
Kivy is used as a framework to visually display the frames while recording. This is optional but can be handy. Kivy can be installed by anaconda as follows:

**Get the latest version of pip and wheel.**

`python -m pip install --upgrade pip wheel setuptools`

**Install dependencies.**

`python -m pip install docutils pygments pypiwin32 kivy.deps.sdl2 kivy.deps.glew`

`python -m pip install kivy.deps.gstreamer` (120MB)

**Install kivy**

`python -m pip install kivy`

You should now able to start up the visual debugger in the serpent environment by typing:

`serpent visual_debugger`

***

# Setting up Geometry Dash and repo
We are almost done, we just have to setup the game itself and download our repo. First, install the game from the Steam client. Our repository already contains a SerpentAI game plug-in that can interact with the Steam version. After installing run the game so Steam automatically installs any missing dls and prerequisites for the game to run on your system. Then, in order to save space in ram and disk space, and reduce the number of parameters of our network we played/learned the game in the smallest available resolution with the highest texture quality. So go to the ingame settings by clicking the gear at the bottom on the main menu. Click on graphics and reduce the resolution to `640x480` and force the texture quality to `high`. Click apply to apply the settings. Exit the menu and you can then close the game. In the future, the game will only be run by SerpentAI commands.

Lastly, download our repo and unpack it in a location of your choice. The location is where you will run the SerpentAI commands from so remember to `cd` to it later in the serpent environment.

***

After installing everything successfully you are able to run our project! See this page on how to run our project.

