### How to run rviz on Docker

```bash
 set-variable -name DISPLAY -value 192.168.0.109:0.0
```

```bash
docker run -it --rm              
             -e DISPLAY=$DISPLAY   
             -e QT_X11_NO_MITSHM=1  
             -v /tmp/.X11-unix:/tmp/.X11-unix:rw 
             -e ROS_MASTER_URI=http://192.168.0.106:11311/    
             -e ROS_IP=192.168.0.109                         
              -net=host  osrf/ros:noetic-desktop-full bash
```