Building NodeJS from source (10.14.2) On Linux Mint 18.1 (Ubuntu 16.04)



Step 1: Install the cross compiler tool chains from http://first.wpi.edu/FRC/roborio/toolchains/
1. `sudo add-apt-repository ppa:wpilib/toolchain`
2. `sudo apt-get update`
3. `sudo apt install frc-toolchain`

Step 2: Acquire NodeJS source code https://nodejs.org/en/download/
1. `wget https://nodejs.org/dist/v10.14.2/node-v10.14.2.tar.gz`
2. `tar xf node-v10.14.2.tar.gz`
3. `cd node-v10.14.2`

Step 3: Build
1. `CC="/usr/bin/arm-frc-linux-gnueabi-gcc" CXX="/usr/bin/arm-frc-linux-gnueabi-g++" ./configure`
2. `CC="/usr/bin/arm-frc-linux-gnueabi-gcc" CXX="/usr/bin/arm-frc-linux-gnueabi-g++" make -j4`