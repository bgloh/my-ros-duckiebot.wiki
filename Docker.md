### How to manage Docker containers and hosts using a Web GUI (Portainer)
- Following instruction is based on the tutorial [How to manage Docker containers and hosts using a Web GUI - Easy Beginners Guide](https://www.youtube.com/watch?v=gQiIVzNc_go)
- Instructions (tested on Widows with Docker installed)
 1. Create docker volume
```bash
 docker volume create portainer_data
```
 2. Create a portainer container
```bash
 docker run -d -p 8000:8000 -p 9000:9000 --name=portainer --restart=always -v /var/run/docker.sock:/var/run/docker.sock  -v portainer_data:/data   portainer/portainer-ce

```

- Edge device configuration -> port 8000 MUST BE OPENED !! <br>
```bash
docker run -d -p 8000:8000 -v /var/run/docker.sock:/var/run/docker.sock -v /var/lib/docker/volumes:/var/lib/docker/volumes -v /:/host -v portainer_agent_data:/data     --restart always     -e EDGE=1     -e EDGE_ID=4e93b553-5cae-4bc3-8218-7cf5698bd27b -e EDGE_KEY=aHR0cDovLzE5Mi4xNjguMC4xMDY6OTAwMHwxOTIuMTY4LjAuMTA2OjgwMDB8NWQ6OWU6ODA6MDE6NGE6ODE6ZjQ6ZjE6ZGY6YzE6ZTk6ZTQ6MDU6OGY6YTM6MzR8NQ -e CAP_HOST_MANAGEMENT=1     -e EDGE_INSECURE_POLL=1     --name portainer_edge_agent     portainer/agent:2.11.1
```

### How to run rviz on Docker with Windows

#### Chocolatey설치
도커는 CLI로 리눅스를 사용합니다. <br/>
CLI에 익숙하지 못한 분은 사용하기 힘들 수도 있습니다. ROS를 사용하다보면 GUI가 꼭 필요한 경우가 있습니다. <br/>
예를 들어 rviz나 gazebo 또는 rqt를 사용해야 되는 상황이죠. 이럴때 윈도우에서 x server를 설치해서 GUI를 사용할 수 있습니다.<br/>
X server를 사용하기 위해서는 먼저 chocolatey를 설치해주는게 편합니다.

~~#### X server 설치~~
~~chocolatey를 설치하셨다면 cmd에 다음 명령어를 쳐주세요.~~
~~```$ choco install vcxsrv ```~~
~~그리고 설정에서 Disable access control를 체그해줍니다.~~

#### XLaunch 설치
설정에서 Disable access control를 체그해줍니다.

#### 환경변수 설정
Powershell에 다음 명령어를 쳐주세요.<br/>
`$ set-variable -name DISPLAY -value 내 컴퓨터 IP 주소:0.0` <br>
IP주소는 ifconfig를 통해 찾을 수 있습니다.


```bash
 set-variable -name DISPLAY -value 192.168.0.109:0.0
```
#### 도커 실행
Powershell에 도커 명령어를 사용하면 Linux bash가 켜집니다. <br/>
ROS버전은 원하는 버전으로 바꿔주시면 됩니다. <br/>
`$ docker run -it --rm -e DISPLAY=$DISPLAY -e QT_X11_NO_MITSHM=1 -v /tmp/.X11-unix:/tmp/.X11-unix:rw osrf/ros:indigo-desktop-full bash`

```bash
docker run -it --rm              
             -e DISPLAY=$DISPLAY   
             -e QT_X11_NO_MITSHM=1  
             -v /tmp/.X11-unix:/tmp/.X11-unix:rw 
             -e ROS_MASTER_URI=http://192.168.0.106:11311/    
             -e ROS_IP=192.168.0.109  
             --privileged                       
             --net=host  osrf/ros:noetic-desktop-full bash
```

``` bash
docker run -it --rm -e DISPLAY=$DISPLAY -e QT_X11_NO_MITSHM=1  -v /tmp/.X11-unix:/tmp/.X11-unix:rw -e ROS_MASTER_URI=http://192.168.0.103:11311/    -e ROS_IP=192.168.0.106 --net=host --privileged osrf/ros:noetic-desktop-full bash
```

### Docker build on remote device
```bash
docker -H duckie@192.168.0.107 build --platform linux/arm  -t bgloh/dt-duckiebot-interface:daffy-arm32v7 .
```

### Docker run on remote device
```bash
docker -H duckie@192.168.0.107 run  -it --rm --net=host  bgloh/my-ros-duckiebot:daffy-arm32v7  /bin/bash
```