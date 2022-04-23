### USEFUL ROS COMMANDS
* build a single package: when called from the package directory <br>
`catkin build --this` <br>
* clean package <br>
`catkin clean` <br>
* Install dependencies ; go to top directory <br>
`rosdep install --from-paths src --ignore-src -r -y`
### ROS INDUSTRIAL TUTORIAL
[ROS Industrial training materials](https://industrial-training-master.readthedocs.io/en/melodic/index.html)

### ROS key update
[ROS key update](https://answers.ros.org/question/325039/apt-update-fails-cannot-install-pkgs-key-not-working/)



### Yolo fix
`/usr/local/lib/python3.8/dist-packages/torch/nn/modules/upsampling.py`
```python
def forward(self,input: Tensor) -> Tensor:
    # change:
    # return F.interpolate(input, self.size, self.scale_factor, self.mode, self.align_corners,
    # recompute_scale_factor = self.recompute_scale_factor)

    # to
    return F.interpolate(input, self.size, self.scale_factor, self.mode, self.align_corners)
```

## Yolo on Duckiebot and Linux Notebook
```bash
docker build -t bgloh/yolo-ros:amd64 .

```
```bash
docker run -it --rm -e DISPLAY=$DISPLAY -e QT_X11_NO_MITSHM=1  -v /tmp/.X11-unix:/tmp/.X11-unix:rw -e ROS_MASTER_URI=http://192.168.0.107:11311/    -e ROS_IP=192.168.0.109 --net=host --privileged bgloh/yolo-ros:amd64  bash

```

```bash
echo "192.168.0.107 duckieironman.local">>/etc/hosts
```

```bash
roslaunch my_detector mydetector.launch
```