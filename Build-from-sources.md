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