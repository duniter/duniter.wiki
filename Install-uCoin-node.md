# Goal of this document

This document is a little guide to install & deploy your own uCoin instance to either:

* Participate writing the blockchain (you need to be a member)
* Have a mirroring node

## 1. Download & Install the software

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
You can [manually build uCoin](https://github.com/ucoin-io/ucoin/wiki/Build-from-sources) if you prefer to have more control on what happens under the hood.

### YunoHost package
A [YunoHost](https://yunohost.org/) [package](https://moul.re/repo/moul/ucoin_ynh/) try to automatize [Node.js 0.12 and uCoin install, to configure, synchronize and run a uCoin node](https://moul.re/repo/moul/ucoin_ynh/src/master/scripts/install). This package doesn't work actually, but you can take inspiration of it.

### Docker

Coming soon.

## 2. Initialize your node

### Config & sync

First of all, run this command to configure your node:

```bash
$ ucoind init
```

You will be asked some questions. If your configuration meets the default, you will only have to answer 1 question about your node's key. Otherwise, you will have more (network, notably). You can find details of this configuration steps in next section, if you need it.

Once the configuration process is over, you can plug onto an existing blockchain using:

```bash
$ ucoind sync metab.ucoin.io 9201
```

uCoin will start to synchronize with `metab.ucoin.io`. You will have a waiting screen detailing the progress.

Once sync is over, you just need to start your node to join the network:

```bash
$ ucoind start
```

Your node should then be autonomous and will try to contact other peers if it finds some.

You can see what happens under the hood with:

```bash
$ ucoind logs
```

### Reconfigure

In case you missed something with your network configuration, you may at any moment use:

```
$ ucoind wizard network-reconfigure
```

You will be prompted for each network part that can be configured.

## 3. Manage your node

### Start & Stop management

Your node should now be up! Let's see the basics on how to manage it.

#### Stop your node

```bash
$ ucoind stop
```

#### Restart your node

```bash
$ ucoind restart
```

#### See logs

```bash
$ ucoind logs
```

#### Wide range of process informations

```bash
$ ucoind info
```

```
┌───────────────────┬───────────────────────────────────────────────────────┐
│ status            │ online                                                │
│ name              │ ucoin_default                                         │
│ id                │ 0                                                     │
│ path              │ /home/cgeek/.ucoin/bin/ucoind                         │
│ args              │ start --mdb ucoin_default --httplogs                  │
│ exec cwd          │ /home/cgeek/dev/ucoin                                 │
│ entire log path   │ /home/cgeek/.config/ucoin/ucoin_default/ucoin.log     │
│ error log path    │ /home/cgeek/.config/ucoin/ucoin_default/ucoin.err.log │
│ out log path      │ /home/cgeek/.pm2/logs/ucoin-default-out.log           │
│ pid path          │ /home/cgeek/.pm2/pids/ucoin-default-0.pid             │
│ mode              │ fork_mode                                             │
│ node v8 arguments │ --harmony                                             │
│ watch & reload    │ ✘                                                     │
│ interpreter       │ /home/cgeek/.ucoin/node/bin/node                      │
│ restarts          │ 0                                                     │
│ unstable restarts │ 0                                                     │
│ uptime            │ 7s                                                    │
│ created at        │ 2015-12-10T18:13:15.006Z                              │
└───────────────────┴───────────────────────────────────────────────────────┘
Revision control metadata
┌──────────────────┬──────────────────────────────────────────┐
│ revision control │ git                                      │
│ remote url       │ https://github.com/ucoin-io/ucoin.git    │
│ repository root  │ /home/cgeek/.ucoin                       │
│ last update      │ 2015-12-10T18:13:15.104Z                 │
│ revision         │ 8cf4e5b8ee7791e61d3a6a5b992f09f5875197d9 │
│ comment          │ Fix: random bug on Travis                │
│ branch           │ HEAD                                     │
└──────────────────┴──────────────────────────────────────────┘
```

### Configuration management

At any moment, you can view/change your configuration with:

```bash
$ ucoind wizard
```

and then restart your node for parameters to be taken into account:

```bash
$ ucoind restart
```

However this command will present you any single parameter of uCoin, which you might not want. You can select a subset of parameters with the following commands:

#### Basic parameters:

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

and then restart your node for parameters to be taken into account:

```bash
$ ucoind restart
```

uCoin will now use 80% of CPU.

## 4. Enjoy!

There we are! You should have your node either computing next block, or just waiting for new data.