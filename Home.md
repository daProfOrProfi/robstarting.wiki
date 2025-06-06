<h2>This will be the place to document ROB2 projects</h2>

### Docker
Download  [docker image](https://hub.docker.com/_/ros/)

```
docker pull ros
```

To start the container, `docker run` is used. <code>-d</code> demonisizes the running container, <code>-v dir_on_host:dir_in_container</code> links a directory or file from the host into the container.

To enable graphical output form the container ([source](https://gist.github.com/janert/e1d8e6ae74a8c94173ef35fa356ce2da))
- on host
  - `xhost +local:`
  - `docker run --net host -v /tmp/.X11-unix:/tmp/.X11-unix ...` will link all conserns about authority from host to container
- in container
  - `export DISPLAY=:0`

`docker run` will start the container and stop the container after finishing the process with id=1. So either a container gets started and in- and ouput are immidiately connected to the calling shell:

```
docker run --net host -rm -it -v /tmp/.X11-unix:/tmp/.X11-unix -v "/home/andre/docker/.ros:/root/.ros/" ros.ad7:latest bash
```

`-rm` removes the container after finishing the bash, `-it` attaches the stdio streams to the calling bash and makes the container interactive.

To run the container in background (daemon):

```
docker run --net host -d -v /tmp/.X11-unix:/tmp/.X11-unix -v "/home/andre/docker/.ros:/root/.ros/" ros.ad7:latest  tail -f /etc/hosts
```

`tail -f /etc/hosts` will ensure that the process with id 1 doesn't stop too soon ...

If using a laptop where network connection changes from time to time, the container need
  - the build in docker dns: `--dns=127.0.0.53`
  - or use a dns service on the host.

```
docker run --net host --dns=127.0.0.53 -d -v /tmp/.X11-unix:/tmp/.X11-unix -v "/home/andre/docker/.ros:/root/.ros/"  ros.ad7:latest  tail -f /etc/hosts
```
<code></code>



{{code|docker pull ros2}}
hi
