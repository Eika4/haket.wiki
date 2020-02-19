## Instructions mining Haket with GPU on Debian and Ubuntu

#### You will need a total of 3 console windows for GPU mining
1. Haket node
2. RPC proxy
3. ethminer

### Console 1: Start the Haket node with mining on

#### TESTING CONFIGURATION

`~/haket/build/aleth/./aleth --no-discovery -m on -t 1 -v 4`

### Console 2: Enable RPC proxy with dopple

`sudo apt update && sudo apt install -y python3`

`cd ~/haket/scripts/dopple/`

`python3 dopple.py ~/.ethereum/geth.ipc http://127.0.0.1:8545`

### Console 3: Connect ethminer to Haket node

`wget https://github.com/ethereum-mining/ethminer/releases/download/v0.17.1/ethminer-0.17.1-linux-x86_64.tar.gz`

`tar xfvz ethminer-0.17.1-linux-x86_64.tar.gz`

`cd bin`

#### For Cuda (NVIDIA)

`./ethminer -U -P http://localhost:8545`

#### For OpenCL (AMD)

`./ethminer -G -P http://localhost:8545`