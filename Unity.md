

### Connection

* main container
```bash
docker run -it --rm -p 10000:10000 unity-robotics:pick-and-place /bin/bash
```
```bash
roslaunch niryo_moveit part_3.launch tcp_ip:=127.0.0.1 tcp_port:=10005
```

* Extra container 
```bash
docker run -it --rm  --net=host  unity-robotics:pick-and-place /bin/bash
```
```bash
export ROS_MASTER_URI=http://127.0.0.1:10000
```