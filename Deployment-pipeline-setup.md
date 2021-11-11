# 1. Outline

This wiki outlines how the deployment pipeline is setup for the beertender robot.

# 2. Setup

- The development setup uses ubuntu 20.04 as base operating system with ROS noetic. 

- The software deployed to the robot is split into several catkin packages and the catkin build system is used to compile the packages.

- Once the packages are compiled and the install directory is created, the software is packaged as a docker image with minimal ROS package setup.

- The robot runs an insecure docker registry and the image is pushed to that docker registry and pulled locally once again.

- A docker compose file runs the software in the robot.

## 2.1. Development machine setup

- Once the IP address of the robot computer is identified, `/etc/hosts` is modified to contain the following line

```sh
192.168.1.89     beertender
```

## 2.2. How to setup docker registry?

- Once docker is installed in the robot (remote machine), a file with the name `daemon.json` is created with the following content in the local machine in `/etc/docker`. This will allow the local machine to recognize the remote machine's docker registry as insecure and will allow HTTP requests. In this case, the remote machine's hostname is beertender.

```sh
{
  "insecure-registries" : ["beertender:5000"]
}
```

- In the remote machine, run the following command to start a registry and this will spin up a container for docker registry.

```sh
docker run -d -p 5000:5000 --restart=always --name registry registry:2
```

## 2.3. How image is deployed?

- A python wrapper in `beertender_robot/tools` is written to wrap around the bash commands using `system()` call.

- To only build a new image, run the following commands:

```sh
source $HOME/beertender_robot/tools/setup.sh
beertender --build
```

- To push the latest `/install` space into the robot, run the following commands:

```sh
source $HOME/beertender_robot/tools/setup.sh
beertender --push beertender
```

## 2.4. How to setup docker-compose?

Run the following two commands in the target machine after installing docker, to setup docker-compose. The reason for doing this workaround is normal docker-compose does not run on `arm` targets.

```
sudo curl -L --fail https://raw.githubusercontent.com/linuxserver/docker-docker-compose/master/run.sh -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose
```

