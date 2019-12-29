## How to start a Docker container with Serial Port access previlege
```bash
docker run -it -p 1880:1880 --group-add dialout --device=/dev/ttyACM0    --name mynodered nodered/node-red 
```