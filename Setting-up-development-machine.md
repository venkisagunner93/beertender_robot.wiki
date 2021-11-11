# 1. Outline

The development machine used in this case has an `x86_64` architecture and the target uses `arm` architecture. The images compiled in the development machine will not work in the target machine. The following steps needs to be carried out for a successful deployment.

# 2. Scripts

The scripts mentioned below are taken from the following link on how to use an `x86_64` development machine to create a `arm` based docker images.

```
# Install the qemu packages
sudo apt-get install qemu binfmt-support qemu-user-static

# This step will execute the registering scripts
docker run --rm --privileged multiarch/qemu-user-static --reset -p yes
```