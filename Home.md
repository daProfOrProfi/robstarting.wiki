<h2>This will be the place to document ROB2 projects</h2>

### Docker
Download  [docker image](https://hub.docker.com/_/ros/)

```
docker pull ros
```

To start the container, `docker run` is used. <code>-d</code> demonisizes the running container, <code>-v dir_on_host:dir_in_container</code> links a directory or file from the host into the container.

To enable graphical output form the container
- on host
  - `xhost +local:`
- in container
  - `export DISPLAY=:0`

 
<code></code>

docker run --net host -d -v /tmp/.X11-unix:/tmp/.X11-unix -v "/home/andre/docker/.ros:/root/.ros/" ros.ad7:latest  tail -f /etc/hosts

{{code|docker pull ros2}}
hi
