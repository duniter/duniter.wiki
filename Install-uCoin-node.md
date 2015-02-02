How to install your own instance of uCoin to either:

* Participate to the writing of the blockchain
* Just have a local passive node for mirroring

Let's go!

## 1. Requirements
* A server
* A GNU/Linux distribution
* [node.js + npm installed](https://github.com/joyent/node/wiki/installing-node.js-via-package-manager)
```bash
sudo apt-get install nodejs nodejs-legacy npm
sudo npm install -g npm
```
* MongoDB installed:
```bash
sudo apt-get install mongodb
```

## 2. Installing uCoin

Simply run:
```bash
$ sudo npm install -g ucoin
```
You can check installed version by using:
```bash
$ ucoind --version
0.10.x
```
## 3. Bootstrapping your node

First of all, run this command:
```bash
ucoind bootstrap metab.ucoin.io 9201
```

### Network configuration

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

##### Local parameters

These parameters are what makes your node available *on your local private network*. In our example, these parameters are:

```bash
[?] IPv4 interface: eth0 192.168.1.18
[?] IPv6 interface: None
[?] Port: 9101
```

You will be likely proposed other parameters for IPv4 & IPv6, depending of your network card configuration. Note that if you select `127.0.0.1` or `::1` values, your node **won't be able to be reached** by other internet nodes. So, unless you want to make a local test, choose other values.

##### Remote parameters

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

### Configure your key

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

### Download the blockchain

Well, you should have nothing to do here: your node will start to sync with the network and start its node work!

Example of output:

```
[2015-02-02 11:19:59.726] [INFO] ucoind - Configuration saved.
[2015-02-02 11:19:59.727] [INFO] sync - Connecting remote host...
[2015-02-02 11:19:59.729] [INFO] sync - Sync started.
[2015-02-02 11:19:59.729] [INFO] sync - Downloading Blockchain...
[2015-02-02 11:19:59.801] [INFO] sync - Blocks #0 to #999...
[2015-02-02 11:20:08.993] [INFO] blockchain - Block #0 added to the blockchain
[2015-02-02 11:20:09.155] [INFO] blockchain - Block #1 added to the blockchain
[2015-02-02 11:20:09.203] [INFO] blockchain - Block #2 added to the blockchain
[2015-02-02 11:20:09.251] [INFO] blockchain - Block #3 added to the blockchain
```

Once the whole blockchain is downloaded, your node will automatically start and be available for incoming data. If you entered a manual key with your member's key material, then your node will also start computing blocks.

## 4. Manage your node

### Start & Stop management

Your node should now be up! You can stop it with ̀`Ctrl + C`, or let it continue.

But you should never have to use the `bootstrap` command again, which resets your local data (blockchain and many other) to start a brand new node.

Instead, you should now use `start` command to start your node if you stopped it. You can also use [forever.js](https://github.com/foreverjs/forever) to handle your node process, which is the tool we advice to use.

#### Forever

##### Installation

```bash
$ sudo npm install -g forever
```

##### Start your node

```bash
$ forever start /usr/bin/ucoind start
```
or change "/usr/.../ucoind" watching where is with : 

```bash
$ which ucoind
```

##### List your forever processes

```bash
$ forever list
```

##### Stop your node

If your only process is ucoin (with id=0):

```bash
$ forever stop 0
```

##### Restart your node

If your only process is ucoin (with id=0):

```bash
$ forever restart 0
```

### Configuration management

At any moment, you can view/change your configuration with:

```bash
$ ucoind wizard
```

But you won't necessarily be interested with *all* parameters, but with few of them. You should use:

```bash
$ ucoind wizard basic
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
$ ucoind wizard pow
[?] Participate writing the blockchain (when member) Yes
[?] Start computation of a new block if none received since (seconds) 1200
[2014-11-21 19:15:53.635] [DEBUG] ucoind - Configuration saved.
```

Here, if you do not want to participate to the writing of the blockchain, just answer "No" to the first question. Otherwise, you will be asked for a delay to wait before computing next block. I suggest value 1200 here. You can put whatever value you want, this is for computation (CPU) saving purposes. This value is in seconds.

### CPU use

You can limit CPU use with the command:

```bash
ucoind config --cpu 0.8
```

then restart your node (for example with `forever restart 0`), and `--cpu` option will be taken into account. You can be sure of it by inspecting your logs:

```bash
forever logs 0 | grep zeros
[...] [INFO] blockchain - Generating proof-of-work with 4 leading zeros... (CPU usage set to 80%)
```

uCoin will use 80% of CPU.

## 5. Enjoy!

There we are! You should have your node either computing next block, or just waiting for new data.