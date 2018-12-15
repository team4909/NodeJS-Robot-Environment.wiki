Building NodeJS from source (10.14.2) On Linux Mint 18.1 (Ubuntu 16.04)

Starting with getting a roborio image running via https://github.com/robotpy/roborio-vm
1. `sudo apt install qemu mkfs unzip`
2. `./create_rootfs.sh ../FRC_roboRIO_*.zip`
3. `./get_linux.sh`
4. `./run_vm.sh`
5. Login with `admin` and no password
6. `wget https://nodejs.org/dist/v10.14.2/node-v10.14.2.tar.gz` (Note: source link from here: https://nodejs.org/en/download/)
7. `tar xzf node-v10.14.2.tar.gz`
8. `cd node-v10.14.2`
9. `opkg install python python-pip make`
10. `export CC="/usr/bin/arm-nilrt-linux-gnueabi-gcc"`
11. `export CXX="/usr/bin/arm-nilrt-linux-gnueabi-g++"`
12. `./configure`
13. `make`



https://github.com/nodejs/node/blob/master/BUILDING.md#unixmacos