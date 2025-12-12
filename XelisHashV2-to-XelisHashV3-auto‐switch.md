This guide lists the necessary steps to configure a seamless transition
from `xelishashv2` mining algorithm to `xelishashv3` following Xelis hard fork
https://github.com/xelis-project/xelis-blockchain/releases/tag/v1.19.0.

### Step 1. Check prerequisites

Make sure:

* Miner version is 1.23.0 or newer
* You are mining to a node or one of the pools that support the auto-switch
* Built-in watchdog is enabled (it is always enabled unless the miner is run with
  `--no-watchdog`)

### Step 2. Enable the auto-switch

Modify your existing config by passing an extra `--enable-fork` parameter
to explicitly opt in for this feature.

### Step 3. Set up overclock (optional)

By default, when switching to v3 the miner will apply the same overclock parameters you use for v2.
If you want to use a different OC config it is possible to override individual settings.
You can do so by prefixing the relevant entries with `[fork]`, for example:

```
--lock-cclock 1470 --cclock 100 --mclock 500    // xelishashv2 OC (pre-fork)
--mclock [fork]400                              // xelishashv3 specific OC overriding the ones set above
```

Here the miner will only change the memory clock offset while still applying the core clock settings
from the original config.

:bulb: **Reminder:** if you're running Linux, don't forget to halve your memory offsets
for Rigel (set the same values as if you were running Windows).

:bulb: **Tip:** you can simulate post-fork miner behaviour by using `--activate-fork`
parameter. This is a good way to verify that the `xelishashv3` OC settings are set correctly.
You may want to use the testnet endpoint of your pool for this particular test.

## FAQ

### What happens at the time of the fork?

When the network reaches block 3282150, the pool will send a signal to the mining client
telling it to switch the algorithm. The watchdog will then restart the miner with a new,
post-fork, config, and the miner will reconnect to the URL and start mining `xelishashv3`.

### What do I do after the fork?

After Xelis has switched over to `xelishashv3`, it is time to change your Rigel config back
to normal, namely remove `--enable-fork`, revise your OC settings if needed, and change the
algorithm to `xelishashv3`.

### What should I do as a pool operator to support the auto-switch?

You need to change the algorithm name in `mining.notify` messages for post-fork jobs from
`"xel/v2"` to `"xel/v3"`:

pre-fork:

```
{"id":<id>,"method":"mining.notify","params":["<job_id>","<timestamp>","<header hash>","xel/v2",true]}
```

post-fork:

```
{"id":<id>,"method":"mining.notify","params":["<job_id>","<timestamp>","<header hash>","xel/v3",true]}
```

:warning: This would only work if your pool's post-fork `xelishashv3` stratum URL is the same as
pre-fork `xelishashv2`.
