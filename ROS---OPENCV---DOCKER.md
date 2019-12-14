
#### How to run opencv docker container with GUI
```bash
SOCK=/tmp/.X11-unix
XAUTH=/tmp/.docker.xauth

touch $XAUTH
xauth nlist $DISPLAY | sed -e 's/^..../ffff/' | xauth -f $XAUTH nmerge -

docker run -i -t --rm \
             -v $XAUTH:$XAUTH:rw \
             -v ~/catkin_ws:/catkin_ws \
             -v $XSOCK:$XSOCK \
             -v /dev/dri/:/dev/dri/    \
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
cv2.waitKey(500)                   # wait until 500 ms
#cv2.destroyAllWindows()            # close windows

# add a line to the image
cv2.line(img,(0,0), (100,100), (255,255,0), 3)
cv2.imshow('image window',img)     # show image
cv2.waitKey(500)                   # wait until 500 ms
```