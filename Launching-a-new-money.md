### Install uCoin node
[Install uCoin node](https://github.com/ucoin-io/ucoin/wiki/Install-uCoin-node)

### Set money parameters
To launch a new money you need to set parameters. For this you can edit the file `~/.config/ucoin/ucoin_default/conf.json`.
* `currency`: "currency_name", in lowercase
* `c`: 0.007376575, % monetary mass growth per year
* `dt`: 2629800, time interval between two UD creation in second
* `ud0`: 100, initial UD value
* `stepMax`: 3, distance between all members?
* `sigDelay`: 157680000, ? in second
* `sigValidity`: 31536000, ? in second
* `msValidity`: 31536000, ? in second
* `sigQty`: 5, mimimum cerfications to be a member
* `sigWoT`: 5, ?

### Prerequisites
Before launching block generation, futures members must certify between them. Two future members with `siqQty` parameter set to 1. Each would have received one certification to be member and then block generation could be launched by one of the members.
* Get minimum members mutually certified to get enough members at launching.
* Check if you can generate first block n°0:
```bash
ucoind gen-next --show --check
```

### Launch the money
* With ucoind running within pm2, launch generation of blocks:
```bash
ucoind gen-next [global_ip_address] [port] [PoW number of zero]
```
Look at [http://[global_ip_address]:[port]/blockchain/current](http://[global_ip_address]:[port]/blockchain/current) if there things displayed. That mean the money is well launched.