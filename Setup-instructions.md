This page contains the install instructions for running our project locally on Windows. Since all our group members are Windows users this guide has only been tested by Windows users. These instructions are based on the install instructions for windows by [SerpentAI](https://github.com/SerpentAI/SerpentAI/wiki/Windows-Installation-Guide), however these are incomplete to get our project running and there were missing libraries for SerpentAI itself. Feel free to try to follow those instructions instead, but be sure to check this page to see if you missed anything.

SerpentAI should also work on Mac and Linux, though you will still need the same prerequisites, so be sure to find those for your platform. You can find detailed instructions at this link for [macOS](https://github.com/SerpentAI/SerpentAI/wiki/Linux-Installation-Guide) and this link for [Linux](https://github.com/SerpentAI/SerpentAI/wiki/Linux-Installation-Guide).

***

# Requirements

* Windows 7 or above
* A 64-bit system
* 15GB of free space (if you wanna install the Visual Studio build tools the easy way)
* Steam
* Geometry Dash on [Steam](https://store.steampowered.com/app/322170/Geometry_Dash/)

# Prerequisites
There are a number of programs and tools that need to be installed to get started. First and foremost, we will use Anaconda for library and environment management. You can follow the instructions at the [Anaconda website](https://conda.io/docs/user-guide/install/windows.html) for the Windows installation. Be sure to test that you can use the anaconda command window and conda commands work.

Next you will Microsoft visual build tools of version 2015 or above. The easiest way to get these is to install the latest version of Microsoft Visual Studio IDE from [here](https://www.visualstudio.com/), however this does take 11GB of space. Another option is installing the building tools manually from [here](https://www.microsoft.com/en-us/download/details.aspx?id=48159), however this does not always seem to work. Be sure to restart after installation.

Then, SerpentAI uses the Redis framework as memory buffer for capturing frames from the game. Redis for Windows is discontinued, but a working version can still be found [here](https://github.com/rgl/redis/downloads). Get the latest 64-bit version. 

Lastly, be sure to have working version of Geometry Dash. We used the Steam version that is available for just 4 bucks [here](https://store.steampowered.com/app/322170/Geometry_Dash/). You could also try to get another version to work, but the network is trained on the steam version. SerpentAI also direct window capture and browser capture, but you will have to setup the game plugin of the game for that created by SerpentAI. More information can be found [here](https://github.com/SerpentAI/SerpentAI/wiki/The-Serpent.AI-Hello-World).

***

# SerpentAI
