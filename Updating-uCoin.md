## With NPM

First, if you use PM2, stop your node:
```bash
$ pm2 stop ucoind
```

Simply run:
* with npm package:
```bash
$ sudo npm install -g ucoin
```

* or with git version:
```bash
$ cd git repository
$ git pull
$ npm install
```

This will actually install or update your current version of ucoin.

If your uCoin instance is run by PM2, you can restart your node with:
```bash
$ pm2 restart ucoind
```