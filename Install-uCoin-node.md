# Goal of this document

This document is a little guide to install & deploy your own uCoin instance to either:

* Participate writing the blockchain (you need to be a member)
* Have a mirroring node

## 1. Download & Install the software

### Linux x64 binary

A build is available for Linux x64 machines. It should work on most recent Linux distributions:

```
$ mkdir ucoin-v0.12
$ curl -kL https://github.com/ucoin-io/ucoin/releases/download/v0.12-beta2/ucoin.tar.gz | tar xz -C ucoin-v0.12
```

### YunoHost package
A [YunoHost](https://yunohost.org/) [package](https://moul.re/repo/moul/ucoin_ynh/) try to automatize [Node.js 0.12 and uCoin install, to configure, synchronize and run a uCoin node](https://moul.re/repo/moul/ucoin_ynh/src/master/scripts/install). This package doesn't work actually, but you can take inspiration of it.

### Build from sources

This procedure has been tested with some GNU/Linux distribution only (Ubuntu 14.04+ and Debian 7/8). It may also work on other distributions, without guarantees. Maybe it works on Windows too.

#### Get Node.js 0.12.x

Get and install Node.js using [nvm](https://github.com/creationix/nvm):

```bash
$ wget -qO- https://raw.githubusercontent.com/creationix/nvm/v0.29.0/install.sh | bash
```

Relaunch your terminal and:

```
nvm install 0.12
```

#### Build uCoin
```bash
$ git clone https://github.com/ucoin-io/ucoin
$ cd ucoin
$ npm install
```
You can check installed version by using:
```bash
$ ./ucoin --version
0.12.x
```
## 2. Initialize your node

### Config & sync

First of all, run this command to configure your node and sync with the blockchain hosted by `metab.ucoin.io` node:
```bash
$ ./ucoin init
```

You will be asked some questions to configure your node. If your configuration meets the default, you have only to answer 1 question about your node's key. Otherwise, you will have more (network, notably). You can find details of this configuration steps in next section, if you need it.

Once the configuration process is over, start to synchronize with another node:


```bash
$ ./ucoin sync metab.ucoin.io 9201
```

uCoin will start to synchronize with `metab.ucoin.io`. You will have a waiting screen detailing the progress.

> Tip: the sync process may be very long, taking one or several hours. To speed it up, you could launch it with the `--nocautious` option which blindly apply blocks without checking them against the rules:


> ```bash
> $ ./ucoin sync metab.ucoin.io 9201 --nocautious
> ```

> Note that you should use this option only if you trust the node you are synchronizing from or if you don't really care about applying incoherent/invalid blocks.

Once sync is over, you just need to start your node to join the network:

```bash
$ ./ucoin start
```

Your node should then be autonomous and will try to contact other peers if it finds some.

### Reconfigure

In case you missed something with your network configuration, you may at any moment use:

```
$ ./ucoin wizard network
```

You will be prompted for each network part that can be configured.

## 3. Manage your node

### Start & Stop management

Your node should now be up! You can stop it with ̀`Ctrl + C`, or let it continue.

But you should never have to use the `init` command again, which resets your local data (blockchain and many other) to start a brand new node.

Instead, you should now use `start` command to start your node if you stopped it. You can also use [pm2](https://github.com/Unitech/pm2) to handle your node process, which is the tool we advice to use.

#### PM2 (requires Node.js & NPM)

If you don't have Node.js installed, see [Get Node.js 0.12.x](#get-nodejs-012x) section above.

##### Installation

```bash
$ npm install -g pm2
```

##### Start your node

```bash
$ pm2 start ./bin/ucoind --name ucoin --interpreter=`which node` --node-args="--harmony" -- start
```

##### List your pm2 processes

```bash
$ pm2 list
```

##### Stop your node

```bash
$ pm2 stop ucoin
```

##### Restart your node

```bash
$ pm2 restart ucoin
```

### Configuration management

At any moment, you can view/change your configuration with:

```bash
$ ./ucoin wizard
```

Restart uCoin for parameters to be taken into account.

You won't necessarily be interested with *all* parameters, but with few of them. You should use:

```bash
$ node --harmony ucoin/bin/ucoind wizard basic
[?] Key's salt: 631371803
[?] Key's password: *********
[?] Network: use automatic configuration? Yes
[?] Participate writing the blockchain (when member) Yes
[?] Start computation of a new block if none received since (seconds) 10
[2015-02-02 12:13:44.021] [DEBUG] ucoind - Configuration saved.
```

#### Proof-of-Work parameters

One thing that may interest you is proof-of-work parameters:

```bash
$ node --harmony ucoin/bin/ucoind wizard pow
[?] Participate writing the blockchain (when member) Yes
[?] Start computation of a new block if none received since (seconds) 1200
[2014-11-21 19:15:53.635] [DEBUG] ucoind - Configuration saved.
```

Here, if you do not want to participate to the writing of the blockchain, just answer "No" to the first question. Otherwise, you will be asked for a delay to wait before computing next block. I suggest value 1200 here. You can put whatever value you want, this is for computation (CPU) saving purposes. This value is in seconds.

### CPU use

You can limit CPU use with the command:

```bash
node --harmony ucoin/bin/ucoind config --cpu 0.8
```

then restart your node (for example with `pm2 restart ucoind`), and `--cpu` option will be taken into account. You can be sure of it by inspecting your logs:

```bash
pm2 logs ucoind | grep zeros
[...] [INFO] blockchain - Generating proof-of-work with 4 leading zeros... (CPU usage set to 80%)
```

uCoin will use 80% of CPU.

## 4. Enjoy!

There we are! You should have your node either computing next block, or just waiting for new data.