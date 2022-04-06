### How to create ROS container from Docker duckietown ROS image
```bash

docker run -it --rm 
               --net host 
               -e VEHICLE_NAME=duckieIronMan 
               -e ROS_MASTER_URI=http://192.168.0.106:11311/ 
               -e ROS_IP=192.168.0.109  
                duckietown/dt-ros-commons:ente-amd64  /bin/bash

```
### Add ip and hostname of master to `/etc/hosts` file to received messages !
```bash
192.168.0.106 duckieironMan.local
```

### host volume mount
```bash
sudo docker run -it --rm -e ROS_MASTER_URI=http://192.168.0.107:11311/ -e ROS_IP=192.168.0.109 -v ~/my-ros-duckiebot/packages:/code/catkin_ws/src/my-ros-duckiebot/packages --net=host  --privileged duckietown/my-ros-duckiebot:v2-amd64   /bin/bash
```