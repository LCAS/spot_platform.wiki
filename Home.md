Welcome to the spot_platform wiki! I will be adding to this section later information about other things not just the containers.

# Docker Containers

![spot-docker drawio](https://github.com/user-attachments/assets/0b1e0495-aaa3-4e54-80e6-d40bd44d6311)

`spot_platform` is [this repository](https://github.com/lcas/spot_platform) and inside this repository we have the file `configs/docker-compose.yaml` which spawn three services.

## `spot_drivers`

L-CAS has created this container to include all the specific ROS drivers and packages (e.g. simulation, control, libraries) that we want to use for the Spot robot platform, we also include things such as Code Server, we define the configuration in this repositories `Dockerfile`.

We build the `spot_drivers` container using the [`docker-build.yml`](https://github.com/LCAS/spot_platform/blob/main/.github/workflows/docker-build.yml) action and publish it with the following image tag:
```
lcas.lincoln.ac.uk/lcas/spot_platform:main
``` 

We base this image on top of the `lcas/ros:jammy-humble` image that is built inside the [lcas/ros-docker-images](https://github.com/LCAS/ros-docker-images) repository, this takes a "base image" and then installs the L-CAS rosdistro apt repositories on top and installs the desktop environment (xfce and novnc).  

The base image in our case is [`ros:humble`](https://github.com/osrf/docker_images/blob/master/ros/humble/ubuntu/jammy/ros-base/Dockerfile), this is published onto Docker Hub by ROS themselves, this takes the `ros:humble-ros-core-jammy` container and install some extra dependencies to make it a full installation.

[`ros:humble-ros-core-jammy`](https://github.com/osrf/docker_images/blob/master/ros/humble/ubuntu/jammy/ros-core/Dockerfile) takes [`ubuntu:jammy`](https://git.launchpad.net/cloud-images/+oci/ubuntu-base/tree/Dockerfile?h=jammy-22.04) and installs the base ROS 2 Humble environment.

[`ubuntu:jammy`](https://git.launchpad.net/cloud-images/+oci/ubuntu-base/tree/Dockerfile?h=jammy-22.04) is an official image and is made `FROM scratch`, meaning that all it does is add the files needed to make the base Linux container into an Ubuntu container.


## `filebrowser`

This is a web-based filebrowser that opens up the `/home/spot` folder natively on the NUC to a web interface exposed on port 8080.
This is useful for downloading data such as bag files.

We are using the docker image [`filebrowser/filebrowser`](https://github.com/filebrowser/filebrowser/blob/master/Dockerfile) which installs the application onto [alpine](https://hub.docker.com/_/alpine)

## `zenoh-bridge-ros2dds`

This is a zenoh router endpoint to access the ROS topics over the network using zenoh, more about this later.

We are using the docker image [`eclipse/zenoh-bridge-ros2dds:latest`](https://hub.docker.com/r/eclipse/zenoh-bridge-ros2dds) which is built by the Eclipse Zenoh team, using their "publish crates" CI action, that is called from the [`zenoh-plugin-ros2dds`](https://github.com/eclipse-zenoh/zenoh-plugin-ros2dds/blob/af1f6bb6801ab92accde6d4616cc11486ef9a612/.github/workflows/release.yml#L160C1-L179C21) using the [release crates CI workflow](https://github.com/eclipse-zenoh/ci/tree/main/publish-crates-docker) which takes the built 'crate' (Rust Lingo) and then pipes it directly into a Docker image. 

# Connecting to the L-CAS Spot Backpack

We are running the following services:
| Service     | Port | Type  |
| ----------- | ---- | ----- |
| Zenoh       | 7447 | tcp   |
| noVNC       | 5801 | http  |
| Code Server | 9999 | https |
| Filebrowser | 8080 | http  |

## `~/.ssh/config`

Add the following lines to your ssh config file, you may have to connect to the `spot-BD-sn123456` network to see what the IP address of the NUC is on the research network (by doing `ip a`).

```
Host spot
  HostName 192.168.80.3
  Port 20022
  LocalForward 15801 127.0.0.1:5801
  LocalForward 19999 127.0.0.1:9999
  LocalForward 17447 127.0.0.1:7447
  User spot
 
Host spot-research
  HostName 10.247.0.0
  User spot
```

## Connecting via UoL - Research wifi
Spot's NUC is connected to the `UoL - Research` network so you can connect to it directly.

Use the following command to connect to the host machine from the Research wifi network:
```
ssh spot-research
```

## Connecting via Spot AP
Spot broadcasts its own wifi network, you can then connect to the network using the credentials in the Teams channel.

Once you have connected to the network you must use port `20022` to access the NUC. You can also use `-L` to forward ports of services to your local machine as the following.

```
ssh -p 20022 -L 15801:5801 spot@192.168.80.3
```

Or if you have configured your ssh config as above, you can use the command

```
ssh spot
```

And as long as you have nothing running on the port you have forwarded locally you can connect to the service in your browser.
