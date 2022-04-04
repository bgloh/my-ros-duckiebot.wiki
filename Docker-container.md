### How to create ROS container from Docker duckietown ROS image
```bash

docker run -it --rm 
               --net host 
               -e VEHICLE_NAME=duckieIronMan 
               -e ROS_MASTER_URI=http://192.168.0.106:11311/ 
               -e ROS_IP=192.168.0.109  
                duckietown/dt-ros-commons:ente-amd64  /bin/bash

```
- Add ip and hostname of client to `/etc/hosts` file to received messages !
```bash
192.168.0.106 duckieironMan.local
```