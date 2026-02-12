# Prerequisites
* Jetson Orin Nano Developer Kit
* MicroSD + MicroSD Reader

# How to setup your jetson orin nano
There are two ways of installing the operating system to your orin. By flashing the sd card yourself or by using the sdk manager. Make sure you use jetson version 6.x.x as any newer version is not supported on the orin. I used Jetson version 6.2.2 which I downloaded here: [link to nvidia download](https://developer.nvidia.com/embedded/jetpack-sdk-62)

If your orin nano does not have the correct firmware installed it will not be able to run Jetson 6.x.x you will need to install Jetson 5 on your SD card and from there schedule a firmware update. Follow [this](https://www.jetson-ai-lab.com/tutorials/initial-setup-jetson-orin-nano/#determine-if-qspi-update-is-necessary) guide to do so

To write the image to your sd card you need a tool like [Rufus](https://rufus.ie/en/) or [Etcher](https://github.com/balena-io/etcher). Since I am using windows I will use rufus but Etcher will work for linux and windows. Use this tool to write the image to your sd card.
<p align="center"><img width="474" height="543" alt="image" src="https://github.com/user-attachments/assets/27d333f9-a206-4663-bb82-1a3fbedaec98" /></p>


After flashing you just install the sd card into your Orin and you should be ready to use it :)
