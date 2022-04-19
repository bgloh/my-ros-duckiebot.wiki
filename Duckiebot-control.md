### Access robot from remote pc or Raspberry pi
1. create container
```bash
docker run -it  -e ROS_MASTER_URI=http://192.168.0.107:11311/ -e ROS_IP=192.168.109 --net=host  --rm osrf/ros:noetic-desktop-full
```
2. add ip and network name of robot to /etc/hosts to receive the contents of message
```bash
echo "192.168.0.107 duckieironman.local">>/etc/hosts
```

### motor control
duckietown github file location <br>
`dt-duckiebot-interface/packages/wheels_driver/include/wheels_driver/dagu_wheels_driver.py` <br>

To run below code, you need to be inside the Docker container(__duckiebot-interface__)<br>
`$ docker exec -it duckiebot-interface bash`
```python                        
import hat_driver
import time

DTHAT=hat_driver.from_env()
hat=DTHAT()
leftMotor=hat.get_motor(1,"left")
MotorDirection = hat_driver.MotorDirection

leftMotor.set(MotorDirection.FORWARD,150) # forward rotation with pwm 150
time.sleep(2)
leftMotor.set(MotorDirection.BACKWARD,150) # backward rotation with pwm 150
time.sleep(2)
leftMotor.set(MotorDirection.RELEASE) #stop

```


# LED control using GPIO
`$ docker run -it --rm --net host  --privileged duckietown/dt-duckiebot-interface:daffy-arm32v7`
```python
mport  RPi.GPIO as GPIO
import time

PIN = 19

GPIO.setmode(GPIO.BCM)
GPIO.setup(PIN,GPIO.OUT)
for i in range(10):
  print("i:{}".format(i))
  GPIO.output(PIN,GPIO.HIGH)
  time.sleep(0.5)
  GPIO.output(PIN,GPIO.LOW)
  time.sleep(0.5)

```




#### LED SERVICE
`rosservice call /robot1/led_emitter_node/set_pattern "pattern_name: {data: LIGHT_OFF}"`

```bash
rosservice call /robot1/led_emitter_node/set_custom_pattern "pattern: {color_list: ['green','yellow','pink','cyan','blue'], color_mask: [1,1,1,1,1], frequency: 1.0, frequency_mask: [1,0,1,0,1]}"
```

 If hostname (i.e. robot name) is ‘duckiebot’
```bash
rosservice call /duckiebot/led_emitter_node/set_custom_pattern "pattern: {color_list: ['green','yellow','pink','cyan','blue'], color_mask: [1,1,1,1,1], frequency: 1.0, frequency_mask: [1,0,1,0,1]}"
```
```
rosservice call /duckiebot/led_emitter_node/set_pattern "pattern_name: {data: LIGHT_ON}"
```
```
rosservice call /duckieIronMan/led_emitter_node/set_pattern "pattern_name: {data: GREEN}"
```
```
rosservice call /duckieIronMan/led_emitter_node/set_pattern "pattern_name: {data: LIGHT_OFF}"
```

```
rosservice call /duckieIronMan/led_emitter_node/set_custom_pattern "pattern: {color_list: ['green','yellow','pink','cyan','blue'], color_mask: [1,1,1,1,1], frequency: 1.0, frequency_mask: [1,0,1,0,1]}"
```
