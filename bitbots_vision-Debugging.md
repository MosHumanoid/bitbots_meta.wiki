Use reconfigure to change the vision and white_balancer parameters.
When running vision_startup.launch, set the debug parameter to true:
```sh
roslaunch bitbots_vision vision_startup.launch sim:=true debug:=true
```
There are no good parameters at present. Use .pickle or .yaml file source, reference[colorPicker](https://github.com/Zcyyy/ColorPicker)。  
How to use rqt_reconfigure refer to [ros.org](http://wiki.ros.org/rqt_reconfigure), call the reconfigure method:
```sh
rosrun rqt_reconfigure rqt_reconfigure  
```
In addition, you need to run the white_balancer package, and in bitbots_bringup, just run the basler_camera.launch. Reference [nodelet](http://wiki.ros.org/nodelet). The corresponding topic needs to be changed. Please refer to vision for specific parameters.

 ## debugging
```sh
roslaunch bitbots_vision vision_startup.launch sim:=true debug:=true
roslaunch bitbots_bringup simulator.launch use_fake_walk:=true
roslaunch bitbots_bringup basler_camera.launch
```
use rqt_reconfigure and image_view as monitor.
 ## TODO:
 - [ ] usb_cam中的ffmeg有bug，目前未解决。bug位置在src/usb_cam.cpp line 449。可能由于ffmeg版本变动或图像格式转换的问题。