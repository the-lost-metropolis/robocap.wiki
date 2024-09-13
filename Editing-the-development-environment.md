# Adding packages / dependencies
### Base image
The base image can be found in `docker/Dockerfile.rbc_dev_base`. It defines a base environment that includes generic utilities for setting up a Docker container for remote development. This includes basic tools like `nano`, `git`, etc. It should not be frequently changed unless there is a critical need.
### ROS image
The ROS image is built on top of the base image, providing additional ROS packages and also Gazebo to faciliate robocap development. When new packages are required for the robocap project, edit the `docker/Dockerfile.rbc_dev_ros` file.

If you want to quickly test out a package, just run installation as normal:
```bash
apt update
apt install <PACKAGE NAME>
```

But this approach means that the next time you launch the container, this package will be gone!

If after testing, you are sure you want to use this package, add a new line to the Dockerfile:
```Dockerfile
# Update the package list and install ROS 2 Humble, Gazebo, and additional packages.
RUN apt-get update && apt-get install -y --no-install-recommends \
    <PACKAGE NAME> \
    && rm -rf /var/lib/apt/lists/*
```

Which will make the package actually part of the docker image.

If you have reached a certain milestone on the project and know that the packages you have so far are probably going to stay the same, please merge different apt-get commands together to save on disk space and build time. I.e.:
```Dockerfile
RUN apt-get update && apt-get install -y --no-install-recommends \
    ros-humble-desktop \
    python3-argcomplete \
    ros-humble-ros-gz \
    < PACKAGE NAME > \
    && rm -rf /var/lib/apt/lists/*
```

# Editing bash environment
You may want to add convenience functions and change environmental variables of the development environment. If this is the case, edit `.vscode/shell_setup.sh`, which is the single script that defines the entire environment of VSCode's default shell in our repository.

# Editing docker container start script
There should be little to no reason to edit the start script. Currently, it only runs the ssh server and an Xpra server, which is the only thing needed for the development process. This may only be needed if the ssh server for Xpra server is misconfigured. In this case, this script can be found in `docker/start.sh`.