
### ROS key update
[ROS key update](https://answers.ros.org/question/325039/apt-update-fails-cannot-install-pkgs-key-not-working/)



### Yolo fix
```python
def forward(self,input: Tensor) -> Tensor:
    # change:
    # return F.interpolate(input, self.size, self.scale_factor, self.mode, self.align_corners,
    # recompute_scale_factor = self.recompute_scale_factor)

    # to
    return F.interpolate(input, self.size, self.scale_factor, self.mode, 
    self.align_corners)
```