## Instructions for testing Haket on Debian and Ubuntu

### Install Dependencies:

`sudo apt update && sudo apt install -y git curl build-essential libleveldb-dev libmicrohttpd-dev`

### Install Cmake:

`wget https://github.com/Kitware/CMake/releases/download/v3.16.4/cmake-3.16.4-Linux-x86_64.tar.gz`

`tar xfvz cmake-3.16.4-Linux-x86_64.tar.gz`

`sudo cp -r cmake-3.16.4-Linux-x86_64/bin /usr/ && sudo cp -r cmake-3.16.4-Linux-x86_64/share /usr/ && sudo cp -r cmake-3.16.4-Linux-x86_64/doc /usr/share/ && sudo cp -r cmake-3.16.4-Linux-x86_64/man /usr/share/`

### Download and Compile the Source Code:

`git clone --recursive https://github.com/eika4/haket.git`

`cd haket && mkdir build && cd build && cmake ..`

`make -j4`  replace 4 with number of threads you want to use... more = faster

### Create a Haket Wallet:

`~/haket/build/aleth-key/./aleth-key createwallet`

### Create an account:

`~/haket/build/aleth-key/./aleth-key new <account_name>`

### Start the blockchain, and start mining with CPU:
#### TESTING CONFIGURATION - this config will change once Haket chain is in production

Use all CPU threads for mining:

`~/haket/build/aleth/./aleth -m on -v 3`

Use 6 CPU threads for mining:
Obviously you can replace '6' with any number you'd like.

`~/haket/build/aleth/./aleth -m on -t 6 -v 3`