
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