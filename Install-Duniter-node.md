# Goal of this document

This document is a little guide to install & deploy your own Duniter instance to either:

* Participate writing the blockchain (you need to be a member)
* Have a mirroring node

## 1. Download & Install the software

### Automated install

Duniter can be easily installed on most Linux machines (either 32bits or 64bits) using the following command:

```
$ curl -kL https://raw.githubusercontent.com/duniter/duniter/master/install.sh | bash
```

or:

```
$ wget -qO- https://raw.githubusercontent.com/duniter/duniter/master/install.sh | bash
```

### Build from sources
You can [manually build Duniter](https://github.com/duniter/duniter/wiki/Build-from-sources) if you prefer to have more control on what happens under the hood.

### YunoHost package
A [YunoHost](https://yunohost.org) [package](https://github.com/duniter/duniter_ynh) install, configure, synchronize and start a Duniter node.

### Docker

Coming soon.

## 2. Initialize your node

### Config & sync

First of all, run this command to configure your node:

```bash
$ duniter init
```

You will be asked some questions. If your configuration meets the default, you will only have to answer 1 question about your node's key. Otherwise, you will have more (network, notably). You can find details of this configuration steps in next section, if you need it.

Once the configuration process is over, you can plug onto an existing blockchain using:

```bash
$ duniter sync twiced.fr 9330
```

Duniter will start to synchronize with `twiced.fr`. You will have a waiting screen detailing the progress.

Once sync is over, you just need to start your node to join the network:

```bash
$ duniter start
```

Your node should then be autonomous and will try to contact other peers if it finds some.

You can see what happens under the hood with:

```bash
$ duniter logs
```

### Reconfigure

In case you missed something with your network configuration, you may at any moment use:

```
$ duniter wizard network-reconfigure
```

You will be prompted for each network part that can be configured.

## 3. Manage your node

### Start & Stop management

Your node should now be up! Let's see the basics on how to manage it.

#### Stop your node

```bash
$ duniter stop
```

#### Restart your node

```bash
$ duniter restart
```

#### See logs

```bash
$ duniter logs
```

#### Wide range of process informations

```bash
$ duniter info
```

```
┌───────────────────┬───────────────────────────────────────────────────────────┐
│ status            │ online                                                    │
│ name              │ duniter_default                                           │
│ id                │ 0                                                         │
│ path              │ /home/cgeek/.duniter/bin/ucoind                           │
│ args              │ start --mdb duniter_default --httplogs                    │
│ exec cwd          │ /home/cgeek/dev/duniter                                   │
│ entire log path   │ /home/cgeek/.config/ucoin/duniter_default/duniter.log     │
│ error log path    │ /home/cgeek/.config/ucoin/duniter_default/duniter.err.log │
│ out log path      │ /home/cgeek/.pm2/logs/duniter-default-out.log             │
│ pid path          │ /home/cgeek/.pm2/pids/duniter-default-0.pid               │
│ mode              │ fork_mode                                                 │
│ node v8 arguments │ --harmony                                                 │
│ watch & reload    │ ✘                                                         │
│ interpreter       │ /home/cgeek/.duniter/node/bin/node                        │
│ restarts          │ 0                                                         │
│ unstable restarts │ 0                                                         │
│ uptime            │ 7s                                                        │
│ created at        │ 2015-12-10T18:13:15.006Z                                  │
└───────────────────┴───────────────────────────────────────────────────────────┘
Revision control metadata
┌──────────────────┬──────────────────────────────────────────┐
│ revision control │ git                                      │
│ remote url       │ https://github.com/duniter/duniter.git    │
│ repository root  │ /home/cgeek/.duniter                       │
│ last update      │ 2015-12-10T18:13:15.104Z                 │
│ revision         │ 8cf4e5b8ee7791e61d3a6a5b992f09f5875197d9 │
│ comment          │ Fix: random bug on Travis                │
│ branch           │ HEAD                                     │
└──────────────────┴──────────────────────────────────────────┘
```

### Configuration management

At any moment, you can view/change your configuration with:

```bash
$ duniter wizard
```

and then restart your node for parameters to be taken into account:

```bash
$ duniter restart
```

However this command will present you any single parameter of Duniter, which you might not want. You can select a subset of parameters with the following commands:

#### Basic parameters:

```bash
$ duniter wizard basic
[?] Key's salt: 631371803
[?] Key's password: *********
[?] Network: use automatic configuration? Yes
[?] Participate writing the blockchain (when member) Yes
[?] Start computation of a new block if none received since (seconds) 10
[2015-02-02 12:13:44.021] [DEBUG] duniter - Configuration saved.
```

#### Proof-of-Work parameters

One thing that may interest you is proof-of-work parameters:

```bash
$ ucoind wizard pow
[?] Participate writing the blockchain (when member) Yes
[?] Start computation of a new block if none received since (seconds) 1200
[2014-11-21 19:15:53.635] [DEBUG] duniter - Configuration saved.
```

Here, if you do not want to participate to the writing of the blockchain, just answer "No" to the first question. Otherwise, you will be asked for a delay to wait before computing next block. I suggest value 1200 here. You can put whatever value you want, this is for computation (CPU) saving purposes. This value is in seconds.

### CPU use

You can limit CPU use with the command:

```bash
duniter config --cpu 0.8
```

and then restart your node for parameters to be taken into account:

```bash
$ duniter restart
```

Duniter will now use 80% of CPU.

## 4. Enjoy!

There we are! You should have your node either computing next block, or just waiting for new data.