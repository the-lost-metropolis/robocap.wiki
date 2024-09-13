# Prerequisites
- [Docker](https://www.docker.com/get-started/)
- [VSCode](https://code.visualstudio.com/)
# Instructions
### Clone this repository
We recommend using Github Desktop, or alternatively just use `git`:
> ```bash
> git clone https://github.com/shiukaheng/robocap.git
> ```
### Build, launch docker, then launch remote VSCode:
> ```bash
> 
>/build_docker.sh # Builds docker images
> # [+] Building 0.7s (19/19) FINISHED                                                                                              docker:default
> # ...
> #  => => naming to docker.io/library/rbc_dev_ros:latest       
> 
> ./launch_docker.sh # Launches development docker
> # SSH public key found. Mounting into container.
> # Launching Docker container on:
> # SSH port: 2222
> # Web port: 8000
> # GUI URL: http://heng-mint2.local:8000
> # Use "./remote_vscode.sh 2222 heng-mint2.local" to launch VSCode in the container
> # Using UID: 1000, GID: 1000
> # Entering daemon mode; any further errors will be reported to:
> #   '/run/user/1000/xpra/S15/server.log'
> # Actual display used: :0
> # Actual log file name is now: '/run/user/1000/xpra/0/server.log'          
>
> ./remote_vscode.sh 2222 heng-mint2.local # Launches a SSH VSCode session
> ```
### Using GUI programs
We use [Xpra](https://github.com/Xpra-org/xpra) (an open-source remote application project) to show GUI programs.
In the VSCode launched from `./remove_vscode.sh`, feel free to launch any GUI program, e.g.:
> ```bash
> glxgears
> # 7686 frames in 5.0 seconds = 1537.179 FPS
> # 7751 frames in 5.0 seconds = 1550.129 FPS
> # ...
> ```
All these GUIs are magically forwarded to a web-based virtual desktop. You can reveal this desktop by using the `gui` shortcut inside the development docker:
> <img width="273" alt="Screenshot 2024-09-13 at 6 32 58 PM" src="https://github.com/user-attachments/assets/7bcd1f28-ddfe-4920-b614-896b9a287445">
VSCode will then prompt you to open a browser window:
> <img width="357" alt="Screenshot 2024-09-13 at 6 34 14 PM" src="https://github.com/user-attachments/assets/489ec4a6-59b5-41d5-a83b-43c768567371">
Which then opens up this virtual desktop:
> <img width="592" alt="Screenshot 2024-09-13 at 6 36 32 PM" src="https://github.com/user-attachments/assets/b8b49187-4aff-4821-8f35-d6a3de658f78">
