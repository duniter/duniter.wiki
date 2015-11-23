## Goal of this document

This document is a little guide to install & deploy your own uCoin instance to either:

* Participate writing the blockchain (you need to be a member)
* Have a mirroring node

## YunoHost package automatization
A [YunoHost](https://yunohost.org/) [package](https://moul.re/repo/moul/ucoin_ynh/) try to automatize [Node.js 0.12 and uCoin install, to configure, synchronize and run a uCoin node](https://moul.re/repo/moul/ucoin_ynh/src/master/scripts/install). This package doesn't work actually, but you can take inspiration of it.

## 1. Requirements
* A server
* A GNU/Linux distribution (only Ubuntu 14.04+ and Debian 8 is currently working)

### Node.js 0.12.x
* [Install Node.js and npm on Debian or on other OS](https://github.com/nodejs/node-v0.x-archive/wiki/installing-node.js-via-package-manager#debian-and-ubuntu-based-linux-distributions)
* [Nodejs 0.12 for Fedora](https://ask.fedoraproject.org/en/question/66233/how-do-i-install-nodejs-v012-on-fedora-21/)

You can check your installation by comparing the versions:

```bash
$ node --version
v0.12.x

$ npm --version
2.11.x

$ node-gyp --version
v0.10.10
```

## 2. Installing uCoin

Simply run:
```bash
$ git clone https://github.com/ucoin-io/ucoin
$ cd ucoin
$ sudo npm install
```
You can check installed version by using:
```bash
$ node --harmony ucoin/bin/ucoind --version
0.12.x
```
## 3. Initializing your node

### Config & sync

First of all, run this command to configure your node and sync with the blockchain hosted by `metab.ucoin.io` node:
```bash
node --harmony ucoin/bin/ucoind init
```

You will be asked some questions to configure your node. If your configuration meets the default, you have only to answer 1 question about your node's key. Otherwise, you will have more (network, notably). You can find details of this configuration steps in next section, if you need it.

Once the configuration process is over, start to synchronize with another node:


```bash
node --harmony ucoin/bin/ucoind sync metab.ucoin.io 9201
```

uCoin will start to synchronize with `metab.ucoin.io`. You will have a waiting screen detailing the progress.

> Tip: the sync process may be very long, taking one or several hours. To speed it up, you could launch it with the `--nocautious` option which blindly apply blocks without checking them against the rules:


> ```bash
> node --harmony ucoin/bin/ucoind sync metab.ucoin.io 9201 --nocautious
> ```

> Note that you should use this option only if you trust the node you are synchronizing from or if you don't really care about applying incoherent/invalid blocks.

Once sync is over, you just need to start your node to join the network:

```bash
$ node --harmony ucoin/bin/ucoind start
```

Your node should then be autonomous and will try to contact other peers if it finds some.

> Note: You can use this command even you already have an existing uCoin database of uCoin v0.11+. In such case, previous data will be completely removed, but **not the configuration** (config will be kept).

### Detailed procedure

#### Configure your key

You should currently have the following message:

```bash
[?] You need a keypair to identify your node on the network. Would you like to automatically generate it? (Y/n)
```

If you are a member of the WoT and want to participate computing the blockchain, you must answer no (`n` answer). In such case, your key will be randomly generated.

In the other case, you have to answer `Y` and will be asked for your personal key materials:

```
[?] Key's salt: my_personal_salt
[?] Key's password: *************
```

#### Network configuration

> !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!

> **!!! Be careful : this section is going to be updated soon ! The network configuration procedure has changed. !!!**

> !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!

If you have this message:

```bash
[?] UPnP does not seem available. Switch to manual network configuration? (Y/n)
```

then you should answer `Y` and follow [Manual network configuration](#manual-network-configuration) paragraph below. Otherwise, follow [Automatic network configuration](#automatic-network-configuration) paragraph.

#### Manual network configuration

The following questions are an helper to configure your node without making too much errors. Here is an example of final valid network configuration:

```bash
[?] IPv4 interface: eth0 192.168.1.18
[?] IPv6 interface: None
[?] Port: 9101
[?] Remote IPv4 88.164.128.33
[?] Remote IPv6 None
[?] Remote port: 9101
```

You can see that network parameters are divided in 2 parts: local & remote parameters.

#### Local parameters

These parameters are what makes your node available *on your local private network*. In our example, these parameters are:

```bash
[?] IPv4 interface: eth0 192.168.1.18
[?] IPv6 interface: None
[?] Port: 9101
```

You will be likely proposed other parameters for IPv4 & IPv6, depending of your network card configuration. Note that if you select `127.0.0.1` or `::1` values, your node **won't be able to be reached** by other internet nodes. So, unless you want to make a local test, choose other values.

#### Remote parameters

These are the network configuration for others to reach your node outside your private network, for example from the Internet:

```bash
[?] Remote IPv4 88.164.128.33
[?] Remote IPv6 None
[?] Remote port: 9101
```

This network data will be publicly available, since your node will send it to ucoin network so your node can be forwarded new data (blocks, peers, ...).

This is where you might need to access your Internet box and open a port, and redirect it to your local ucoin instance whose parameters are (in our example):

```bash
[?] IPv4 interface: eth0 192.168.1.18
[?] IPv6 interface: None
[?] Port: 9101
```

Once you done with network parameters, you can configure your key with [Configure your key](#configure-your-key) paragraph.

#### Automatic network configuration

If you reached this paragraph, you should be able to see something like this in your console:

```bash
-----------
Remote access: 88.163.127.43:31869
Local access: 192.168.1.35:55762
-----------
```

This means your network and node are fully configured for networking part. Of course, you will have different values than above. That's normal. You can now configure your key on next paragraph.
## 4. Manage your node

### Start & Stop management

Your node should now be up! You can stop it with ̀`Ctrl + C`, or let it continue.

But you should never have to use the `init` command again, which resets your local data (blockchain and many other) to start a brand new node.

Instead, you should now use `start` command to start your node if you stopped it. You can also use [pm2](https://github.com/Unitech/pm2) to handle your node process, which is the tool we advice to use.

#### PM2

##### Installation

```bash
$ sudo npm install -g pm2
```

##### Start your node

```bash
$ pm2 start node --harmony ucoin/bin/ucoind --name ucoin --interpreter=node --node-args="--harmony" -- start
```
or change "/usr/.../ucoind" watching where is with : 

```bash
$ which ucoind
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

##### Update your node

```bash
$ cd git repository
$ git pull
$ sudo npm install
$ pm2 reload ucoin
```

### Configuration management

At any moment, you can view/change your configuration with:

```bash
$ node --harmony ucoin/bin/ucoind wizard
```

and the restart your node with `pm2 restart ucoind`.

But you won't necessarily be interested with *all* parameters, but with few of them. You should use:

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

## 5. Enjoy!

There we are! You should have your node either computing next block, or just waiting for new data.