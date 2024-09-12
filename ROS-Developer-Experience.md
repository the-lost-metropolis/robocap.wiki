# Summary
ROS projects are tedious to work with, since it requires a lot of system-wide configuration. Thus, we use Docker to containerize and virtualize all this configuration into a more manageable format. This document provides the guidelines and justifications on how to develop for this project.

# Context
ROS gets real messy real quick. Oftentimes, specific packages require specific ROS versions, for which specific ROS versions require specific Ubuntu distributions, for which requires the installation of system-wide dependencies. As such, to keep ROS development a calm experience 😌, we decided to use Docker to keep all the dependencies nicely packaged.

However, using ROS with Docker is not _that_ trivial. During the development process of ROS projects, we often resort to GUIs, of which requires x-forwarding from the Docker to the external environment.

In the quest of better integration of Docker to the development process, in the last iteration of the project, we setup the repo to be ran with dev containers. Here was the experience:

### Positives
> * Decent integration with VSCode, like automatically building and running the container
### Negatives
> * Spotty support outside of VSCode
> * Requires learning a different way of configuring Docker containers, different from regular `docker` or `docker-compose` syntax
> * Hard to define custom logic to handle host system specific behaviours: e.g. when the system has an Nvidia GPU or not
> * Requires manual reconfiguring of host system to allow for X11 forwarding


The main challenge is mainly dealing with GUIs from ROS, since dev containers don't seem to be developed for GUIs in mind. It required OS specific configuration to enable X11 forwarding, and is often buggy or causes crashes. Also, it was hard to define custom scripting logic to modify the Docker configuration based on the host system.

To address the challenges in forwarding GUIs from the container to different host systems, we will ditch X11 forwarding for Xpra, a remote display server that allows smoother X-forwarding experiences. Critically, it exposes a web-based interface that can launch GUI programs in the Docker, which solves the cross-platform issue.

For dealing with host OS dependent Docker behaviour, we will switch from using dev containers to instead using good'ol bash and Dockerfiles.

# Supported development environments
To reduce the stress of supporting different environments during development, we will assume all development machines are Linux based. However, the only true requirements of the system are:
* Capable of running bash scripts
* Can launch Docker containers
In theory, MacOS should run it with no issue, and Windows devices should too with WSL.

# Seperation of states
In the development environment, we can split the state of the environment into three portions.

* Underlay image, for which should change minimally, containing:
    > The underlay state will be comitted into the git repo as the Dockerfile only, and recreated during the Docker build process.
    * The base Ubuntu Jammy image
    * The base installation of ROS2 Humble and Gazebo Fortress
    * All dependent ROS packages in which we will not touch the source code

* Source code, which normally changes contains:
    > The source code state will be directly comitted into the git repo, as it is the most important aspect of the repository.
    > Within the container, all files within `/root/repo` are classed as source code.
    * Preset configuration of the development environment (Script for what to launch, VSCode configurations, etc.)
    * All the custom nodes used in our project
    * All the launchfiles used in our project
    * All other sorts of configuration
    * External packages that we had to modify the source code of

* Development state, which contains:
    > The development state will NOT be comitted into the git repo, however, we will make use of a volume to make it persist between containers, such that it accelerates the development experience, or keeps logs of things that are happening. All of development state should be containerized in a single volume mounted in `/root/dev_state/`.
    * Builds from ROS packages
    * Temporary files from development tools

* Temporary state
    > The temporary state are things that should not persist even during sessions. 
    > Any modification not in `/root/repo` or `/root/dev_state` are temporary states.

# Development process

TODO!

Draft:
- How to start development environment
    - By default opening a perfectly configured IDE
- What to do when you require a new system package / modify the underlay
- What to do when you want to add thing to source code state
    - If in source code folder, good
    - If not in source code folder, symlink
- What to do when you want to add thing to development state
    - Same as above
- How to clear development state, and why!
- How to clear temporary state