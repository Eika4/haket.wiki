## Useful RPC Commands For Testing

### When testing you may want to check the block difficulty and compare that to your account balance to verify that block reward = difficulty

* #### Make sure your Haket node is running in a console window

* #### Open a new console window for your RPC commands

* #### Keep in mind that numbers are in hexadecimal format

### Make sure you have nc installed to use the websocket

`apt install netcat-openbsd`

### Get Your Haket Account Balance

`echo '{"jsonrpc":"2.0","method":"eth_getBalance","params":["0x<YOUR-ADDRESS>", "latest"],"id":1}' | nc -U ~/.ethereum/geth.ipc`

### Get The Total Difficulty (and block difficulty)

`echo '{"jsonrpc":"2.0","method":"eth_getBlockByNumber","params":["0x<BLOCK-NUMBER>", true],"id":1}' | nc -U ~/.ethereum/geth.ipc`

Example for checking difficulty of the first block mined:

`echo '{"jsonrpc":"2.0","method":"eth_getBlockByNumber","params":["0x01", true],"id":1}' | nc -U ~/.ethereum/geth.ipc`

Example for checking difficulty of the 125th block mined:

`echo '{"jsonrpc":"2.0","method":"eth_getBlockByNumber","params":["0x7D", true],"id":1}' | nc -U ~/.ethereum/geth.ipc`

#### If everything is working properly, the account balances (total production) will equal the total difficulty of the network.