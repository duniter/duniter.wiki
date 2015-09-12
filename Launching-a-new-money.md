# How launching a new money

## Install uCoin node
[Install uCoin node](https://github.com/ucoin-io/ucoin/wiki/Install-uCoin-node)

## Set money parameters
To launch a new money you need to set parameters:
* currency: "name_currency", in lowercase
* c: 0.007376575, monetary mass growth per year
* d: 2629800, time interval between two UD creation
* ud0: 100, initial UD value
* stepMax: 3, distance between all members?
* sigDelay: 157680000, ?
* sigValidity: 31536000, ?
* msValidity: 31536000, ?
* sigQty: 5, number of cerfications to be a member
* sigWoT: 5, ?

## Prerequisites
* Check if you can generate first block:
ucoind gen-next --show --check # Check if you can generate first block
* Get minimum members mutually certified to get enough members at launching

## Launch the money
ucoind gen-next <global_ip_address> <port> <PoW number of zero> # With ucoind running within pm2
look at http://<global_ip_address>:<port>/blockchain/current if there things displayed. That mean the money is well launched.