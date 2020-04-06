使用reconfigure对vision和white_balancer的参数进行调节。
在运行vision_startup.launch时,设置debug参数为true:
```sh
roslaunch bitbots_vision vision_startup.launch sim:=true debug:=true
```
目前没有比较好的参数供参考。使用的.pickle或.yaml文件来源，参考[colorPicker](https://github.com/Zcyyy/ColorPicker)。  
rqt_reconfigure的使用方法参考[ros.org](http://wiki.ros.org/rqt_reconfigure),调用reconfigure的方法:
```sh
rosrun rqt_reconfigure rqt_reconfigure  
```
除此之外，还需要运行white_balancer包，在bitbots_bringup中，直接运行basler_camera.launch即可。参考[nodelet](http://wiki.ros.org/nodelet)。需要对相应的topic进行更改，具体参数参考vision。

 ## TODO:
  - [] usb_cam中的ffmeg有bug，目前未解决。bug位置在src/usb_cam.cpp line 449。可能由于ffmeg版本变动或图像格式转换的问题。