Welcome to the spot_platform wiki! I will be adding to this section later information about other things not just the containers.

# Docker Containers

![spot-docker drawio](https://github.com/user-attachments/assets/0b1e0495-aaa3-4e54-80e6-d40bd44d6311)

`spot_platform` is [this repository](https://github.com/lcas/spot_platform) and inside this repository we have the file `configs/docker-compose.yaml` which spawn three services.

## `spot_drivers`

## `filebrowser`

This is a web-based filebrowser that opens up the `/home/spot` folder natively on the NUC to a web interface exposed on port 8080.
This is useful for downloading data such as bag files.

We are using the docker image [`filebrowser/filebrowser`](https://github.com/filebrowser/filebrowser/blob/master/Dockerfile) which installs the application onto [alpine](https://hub.docker.com/_/alpine)

## `zenoh-bridge-ros2dds`

This is a zenoh router endpoint to access the ROS topics over the network using zenoh, more about this later.

We are using the docker image [`eclipse/zenoh-bridge-ros2dds:latest`](https://hub.docker.com/r/eclipse/zenoh-bridge-ros2dds) which is built by the Eclipse Zenoh team, using their "publish crates" CI action, that is called from the [`zenoh-plugin-ros2dds`](https://github.com/eclipse-zenoh/zenoh-plugin-ros2dds/blob/af1f6bb6801ab92accde6d4616cc11486ef9a612/.github/workflows/release.yml#L160C1-L179C21) using the [release crates CI workflow](https://github.com/eclipse-zenoh/ci/tree/main/publish-crates-docker) which takes the built 'crate' (Rust Lingo) and then pipes it directly into a Docker image. 