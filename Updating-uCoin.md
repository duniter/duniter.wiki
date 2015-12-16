## Update your software

### Automated install

uCoin can be easily installed on most Linux machines (either 32bits or 64bits) using the following command:

```
$ curl -kL https://raw.githubusercontent.com/ucoin-io/ucoin/master/install.sh | bash
```

or:

```
$ wget -qO- https://raw.githubusercontent.com/ucoin-io/ucoin/master/install.sh | bash
```

### Build from sources
You can also [manually build uCoin](https://github.com/ucoin-io/ucoin/wiki/Build-from-sources).

## Restart your node

Then, restart your node using:

```
$ ucoind restart
```