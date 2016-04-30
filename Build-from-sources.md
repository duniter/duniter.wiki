This procedure has been tested with some GNU/Linux distribution only (Ubuntu 14.04+ and Debian 7/8). It may also work on other distributions, without guarantees. Maybe it works on Windows too.

#### Get Node.js 5.x

Get and install Node.js using [nvm](https://github.com/creationix/nvm):

```bash
$ wget -qO- https://raw.githubusercontent.com/creationix/nvm/v0.29.0/install.sh | bash
```

Relaunch your terminal and:

```
nvm install 5
```

#### Build Duniter
```bash
$ git clone https://github.com/duniter/duniter
$ cd duniter
$ npm install
```
You can check installed version by using:
```bash
$ duniter --version
0.20.x
```