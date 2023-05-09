## Jetson AGX Orin Developer kit
Instruction to set this up with jetpack are available [here](https://developer.nvidia.com/embedded/learn/get-started-jetson-agx-orin-devkit). In case, this fails, download [Nvidia SDK Manager](https://developer.nvidia.com/embedded/learn/get-started-jetson-agx-orin-devkit) and follow the instructions. [More info](https://docs.nvidia.com/sdk-manager/install-with-sdkm-jetson/index.html)

To get the version of the jetpack installed, use `sudo apt-cache show nvidia-jetpack`, for cuda version `nvcc --version`

### Install & remove ZED SDK on Jetson
[From here](https://www.stereolabs.com/docs/installation/linux/). To remove ZED SDK `sudo rm -R /usr/local/zed/`

### Install the driver for capture card
[From here](https://www.stereolabs.com/docs/get-started-with-zed-x/#driver-installation). Reboot the jetson.

### Get started
* `cd /usr/local/zed/tools`
* `./ZED_Explorer` to open the live streaming of the camera. `./ZED_Depth_Viewer` shows the depth image and so on. If the camera fails to open try `sudo systemctl restart zed_x_daemon`

## Jetson Nano
### General
* Jetson nano does not have built in wifi. So the best way to set up wifi would be to use an adaptor. One of the many possible solutions (but not all would work, for eg. TP link 2357:0105 Archer T1U which uses MT7610U) is to use **Edimax EW-7611ULB (Edimax N150)** wifi + Bluetooth adaptor. 


#### Instructions for setting up Edimax EW-7611ULB
* Uses ```rtl8723bu``` driver available [here](https://github.com/lwfinger/rtl8723bu)
* Detailed instructions to set up available [here](https://learn.sparkfun.com/tutorials/adding-wifi-to-the-nvidia-jetson/all)


#### Setting up CSI camera

* Jetson nano can work with Raspberry Pi **V2** Camera and NOT V1
* Instructions [here](https://www.jetsonhacks.com/2019/04/02/jetson-nano-raspberry-pi-camera/)
* [JetsonHacks Github](https://github.com/JetsonHacksNano/CSI-Camera)




