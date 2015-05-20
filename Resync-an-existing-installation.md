# First: update your uCoin software!

    $ npm install -g ucoind

And then check your version

    $ ucoind --version
    0.11.3

# If you use PM2

## Stop your instance

You can check you are using pm2 by launching:

    $ pm2 list
    ┌──────────┬────┬──────┬───────┬────────┬─────────┬────────┬──────────────┬──────────┐
    │ App name │ id │ mode │ pid   │ status │ restart │ uptime │ memory       │ watching │
    ├──────────┼────┼──────┼───────┼────────┼─────────┼────────┼──────────────┼──────────┤
    │ ucoind   │ 8  │ fork │ 24475 │ online │ 2       │ 2m     │ 107.906 MB   │ disabled │
    └──────────┴────┴──────┴───────┴────────┴─────────┴────────┴──────────────┴──────────┘

If you have such an entry, even with another status than `online`, then you are using PM2.

You can stop your instance with:

    $ pm2 stop ucoind
    ┌──────────┬────┬──────┬───────┬─────────┬─────────┬────────┬──────────────┬──────────┐
    │ App name │ id │ mode │ pid   │ status  │ restart │ uptime │ memory       │ watching │
    ├──────────┼────┼──────┼───────┼─────────┼─────────┼────────┼──────────────┼──────────┤
    │ ucoind   │ 8  │ fork │ 24475 │ stopped │ 2       │ 0      │ 0 B          │ disabled │
    └──────────┴────┴──────┴───────┴─────────┴─────────┴────────┴──────────────┴──────────┘

## Reset your data

> N.B.: reseting your data **will not reset your configuration**.

You can reset your data using:

    $ ucoind reset data
    [2015-05-21 00:00:16.044] [WARN] ucoind - Data successfuly reseted.

## Initialize your node again

Just like in [Install uCoin node tutorial](https://github.com/ucoin-io/ucoin/wiki/Install-uCoin-node#3-initializing-your-node), you can initialize your node using:

    $ ucoind init metab.ucoin.io 9201

## Restart your node

Since you are using PM2, you can simply restart your node with:

    $ pm2 restart ucoind
    ┌──────────┬────┬──────┬───────┬────────┬─────────┬────────┬──────────────┬──────────┐
    │ App name │ id │ mode │ pid   │ status │ restart │ uptime │ memory       │ watching │
    ├──────────┼────┼──────┼───────┼────────┼─────────┼────────┼──────────────┼──────────┤
    │ ucoind   │ 8  │ fork │ 26103 │ online │ 2       │ 0s     │ 11.715 MB    │ disabled │
    └──────────┴────┴──────┴───────┴────────┴─────────┴────────┴──────────────┴──────────┘