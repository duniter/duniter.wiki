# First: update your DUniter software!

    $ npm install -g ucoin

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

## Synchronize your node again

Just like in [Install uCoin node tutorial](https://github.com/ucoin-io/ucoin/wiki/Install-uCoin-node#3-initializing-your-node), you can synchronize your node using:

    $ ucoind sync metab.ucoin.io 9201

## Restart your node

Since you are using PM2, you can simply restart your node with:

    $ pm2 restart ucoind
    ┌──────────┬────┬──────┬───────┬────────┬─────────┬────────┬──────────────┬──────────┐
    │ App name │ id │ mode │ pid   │ status │ restart │ uptime │ memory       │ watching │
    ├──────────┼────┼──────┼───────┼────────┼─────────┼────────┼──────────────┼──────────┤
    │ ucoind   │ 8  │ fork │ 26103 │ online │ 2       │ 0s     │ 11.715 MB    │ disabled │
    └──────────┴────┴──────┴───────┴────────┴─────────┴────────┴──────────────┴──────────┘

# Pro tips

## Fast synchronization

By default, `sync` will operate with branch mechanism and also *strongly check* every single block it receives.

You may want to withdraw such mechanisms during your synchronization, for example because you trust the node you are synchronizing from, thus do not need to check every block and accept to loose branching during the time of a long-run sync.

To disable block checking, use `--nocautious` option:

    $ ucoind sync twiced.fr 9201 --nocautious

### Incoming feature (v0.12.x)

To disable branching, use `--nofork` option:

    $ ucoind sync twiced.fr 9201 --nofork

You can combine these:

    $ ucoind sync twiced.fr 9201 --nocautious --nofork

## Change configuration at any moment

No matter when, you can launch `config` command of uCoin to change some parameters. All you need is to restart your node once config is saved for your node to reload new parameters.

For example, if we want the node not to use 100% of CPU power but only 60%, we could do:

    $ ucoind config --cpu 0.6

And then reload parameters by restarting DUniter :

    $ pm2 restart ucoind
