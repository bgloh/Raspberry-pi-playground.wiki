
#### How to run opencv docker container with GUI
```bash
OCK=/tmp/.X11-unix
XAUTH=/tmp/.docker.xauth

touch $XAUTH
xauth nlist $DISPLAY | sed -e 's/^..../ffff/' | xauth -f $XAUTH nmerge -

docker run -i -t --rm \
             -v $XAUTH:$XAUTH:rw \
             -v ~/catkin_ws:/catkin_ws \
             -v $XSOCK:$XSOCK \
             --net host  \
             --ipc host  \
             -e XAUTHORITY=$XAUTH \
             -e DISPLAY=$DISPLAY \
             --name ros \
             mpkuse/kusevisionkit:ros-kinetic-vins   \
             bash
```

python code

```python
import cv2                         # import opencv
img = cv2.imread("images.jpeg")    #  read jpg image
cv2.imshow('image window',img)     # show image
cv2.waitKey(1000)                  # wait until 1000 ms
cv2.destroyAllWindows()           # close windows
```