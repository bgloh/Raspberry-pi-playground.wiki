## Multi machine communication for ROS Docker

dockerfile
```bash

FROM ros:indigo-ros-base
# install ros tutorials packages
RUN apt-get update && apt-get install -y \
    ros-indigo-ros-tutorials \
    ros-indigo-common-tutorials \
    && rm -rf /var/lib/apt/lists/

```
Build docker image <br>
```bash 
$ docker build -t ros:ros-tutorials
```


Master and Talker docker containers are at the same machine, i.e. notebook. <br>
The listener container is at the Raspberry pi.

### Master
```bash
sudo docker run -it --rm \
                 --net=host   \
                 --name master \
                   ros:ros-tutorials roscore


```

### Listener
```bash
 sudo docker run -it --rm      \
--net=host  \
--name listener23  \
--env ROS_IP=192.168.0.21   \
--env ROS_MASTER_URI=http://192.168.0.2:11311    \
--add-host=brian-900X3G:192.168.0.2  \
ros:ros-tutorials     \
rosrun roscpp_tutorials listener
```

### Talker
```bash
sudo docker run -it --rm  \
--name talker2     \
--net=host      \
ros:ros-tutorials     \
rosrun roscpp_tutorials talker


```
### roslaunch
```bash
<launch>
<node pkg="beginner_tutorials" name="talker" type="talker.py" output="screen">
</node>
</launch>


```


