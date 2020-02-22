## Useful RPC Commands

### Verify that block reward = difficulty

* #### Make sure your Haket node is running in a console window

* #### Open a new console window for your RPC commands

* #### Keep in mind that numbers are in hexadecimal format

### Install netcat to communicate with the unix socket

`apt install netcat-openbsd`

### Get Your Haket Account Balance

`echo '{"jsonrpc":"2.0","method":"eth_getBalance","params":["0x<YOUR-ADDRESS>", "latest"],"id":1}' | nc -U ~/.ethereum/geth.ipc`

### Get The Total Difficulty

Check block data from a specific block number:

`echo '{"jsonrpc":"2.0","method":"eth_getBlockByNumber","params":["0x<BLOCK-NUMBER>", true],"id":1}' | nc -U ~/.ethereum/geth.ipc`

Check block data from the most recent block:

`echo '{"jsonrpc":"2.0","method":"eth_getBlockByNumber","params":["latest", true],"id":1}' | nc -U ~/.ethereum/geth.ipc`

#### Total Production == Sum of all account balances

#### Sum of all account balances == Total Difficulty - 17179869184

#### We subtract 17179869184 for the genesis block difficulty, which did not generate a block reward