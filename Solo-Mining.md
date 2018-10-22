### Solo Mining requirements:

1 Ensure the network hashrate is low to solo mine

2 Grab the QT wallet

3 Create a config file, config the RPC port, ensure the server is setup and allows the IP address of your hardware.

4 Configure the miner and point it to RPC IP / Port of the computer where the wallet is running

5 Profit



### Safety Measures:
Take a backup of your wallet
Encrypt your wallet
Never add any external IP to your config file.


## Solo mining on same machine as wallet

1. First Download and install the QT wallet to solo mine.

2. Once done let the wallet to synchronize completely. Wait until you see the check mark at the bottom right corner of your wallet and says “synchronization finished” or “up to date”.

3. Once the blockchain has been downloaded completely, close your wallet and open the wallet configuration file. 
   C:\Users\Propriétaire\AppData\Roaming\ZEON\zeon.conf       

rpcuser=USERNAME

rpcpassword=PASSWORD

rpcallowip=127.0.0.1

rpcport=21944

server=1

listen=1

daemon=1

4. Here we’ve used z-enemy.exe as an example. Download the mining software that supports solo mining and configure it appropriately.

## NVIDIA -

z-enemy.exe -a hex -o http://127.0.0.1:21944 -u USERNAME -p PASSWORD --coinbase-addr=[wallet address] -f 2

New Faster z-enemy 1.15a Nvidia GPU Miner With HEX Support
The new z-enemy 1.15 has also added support for the new HEX mining algorithm 
that has been announced just a few days ago .

The working principle of HEX is calculating the block hash with a pseudo-random sequence of 16 different algorithms (kernels): BLAKE / BMW / GROESTL / JH / KECCAK / SKEIN / LUFFA / CUBEHASH / SHAVITE / SIMD / ECHO / HAMSI / FUGUE / SHABAL / WHIRLPOOL / SHA2. The latest public release of z-enemy-1.15a has a fix for the difficulty and allows you to use maximum intensity of up to 25 in order to further increase the performance of HEX with another +7% to +15% if your GPUs can handle the extra load properly. If you are looking for new coins using new mining algorithms, then ZEON and HEX might be an interesting choice for you,


# Windows Downloads:

– Download z-enemy 1.15a Windows CUDA 9.1 32-bit
https://mega.nz/#!xC40GYLI!C_HL0DE3XSj_KfQcdmVtbdzjpMpoLEcnM9X8jdNVkZ8

– Download z-enemy 1.15a Windows CUDA 9.1 64-bit
https://mega.nz/#!5GgiGKST!-f2MQ4xJ16Kp4H6P4tOf7vTz0Sh4nWdnwxy_cSJjrQ8

– Download z-enemy 1.15a Windows CUDA 9.2 32-bit
https://mega.nz/#!VH52HIjL!L4BtWL8oKCDunpOTAJTSIkjY0ZNLhtKCAoL1QNQmvZ4

– Download z-enemy 1.15a Windows CUDA 9.2 64-bit
https://mega.nz/#!NOpWnCIK!ivwEX5zW6NzyBVp5TVPU0imSHUqZFl2kSKxli0OA1fs

Linux Download (HiveOS & Ubuntu):
– Download z-enemy 1.15a Linux CUDA 9.1
https://mega.nz/#!1LokFI7A!0_wuZAwH3AEK6t_kTb6Er1cpjBi3oXjrqsKZmgSTi0A

– Download z-enemy 1.15a Linux CUDA 9.2
https://mega.nz/#!JGhWGATC!OhjXzrgYr57zOmZ_brs8yzHuz9UyFGGLvtTEalrk7Ak



## AMD -

sgminer.exe -k hex -o http://127.0.0.1:21944 -u USERNAME -p PASSWORD -I 18


https://github.com/Pubfred/sgminer-hex/archive/v0.4.zip
https://github.com/Pubfred/sgminer-hex/archive/v0.4.tar.gz









