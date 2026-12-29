---
---

# FAQ

Frequently asked questions

## I'm having problems making a payment / I can't find a route

If your channels are active and have enough sending capacity (see [below](#why-can-i-send-less-than-my-lightning-balance)), try these steps:

1. **Reset your payment routing profile:** If payments keep failing (for example with `TemporaryChannelFailure`), timing out, or getting stuck pending across different recipients, LND's Mission Control may be holding stale routing penalties. Go to `Menu` > `Settings` > `Embedded Node` > `Troubleshooting` (or `Menu` > `Settings` > `Embedded Node` > `Advanced` > `Pathfinding`) and press `Reset payment routing profile`. This clears LND's routing history without affecting your channels or funds. If you keep running into this repeatedly and have `Bimodal Pathfinding` enabled under `Advanced` > `Pathfinding`, try turning it off to use the `apriori` estimator (the default for new installs starting in ZEUS v13.3.0) and restarting ZEUS.

2. **Enable or reset Express Graph Sync:** By default, ZEUS learns about the lightning network graph using P2P gossip, which can take some time. To speed up graph sync and improve payment reliability, go to `Menu` > `Settings` > `Embedded Node` > `Express Graph Sync`, enable it, and restart ZEUS. You can go to `Menu` > `Network Info` at any point to see how much of the lightning network your node knows about. If your graph looks sparse or stale, enable `Reset express graph sync on startup` (under `Express Graph Sync` or `Troubleshooting`) and restart. Starting in ZEUS v13.3.0, resetting Express Graph Sync on startup also resets your payment routing profile automatically (on earlier versions, it only refreshes the network graph).

3. **Raise your maximum payment fee:** If you still can't complete a payment, you may need to bump up your max payment fee. You can find this under 'Advanced settings' on the payment request view or under `Menu` > `Settings` > `Payments`.

Note: `Rescan wallet` only rescans on-chain Bitcoin transactions and will not fix Lightning payment routing issues.

## Why can I send less than my Lightning balance?

Your Lightning balance on the Home screen and your **sending capacity (outbound)** represent different things. The balance includes funds on your side of your channels, while sending capacity accounts for channel reserves and whether your channels are active.

A **channel reserve** is an amount you must keep on your side of a channel rather than spend through Lightning. It is still part of your balance, not a fee that has been charged or funds that have disappeared. Funds in offline channels also cannot be sent until those channels are active again.

For example, your Home screen might show **12,291 sats**, but your sending capacity might be **11,243 sats**. A **12,000-sat** payment exceeds that capacity even though it is less than your balance. Check the **Outbound** amount in Channels and the **Local Reserve** in each channel's details. See [Channel Balance](../../using-zeus/channels.md#channel-balance) for an explanation of these amounts.

If your version of ZEUS shows **Available to send** on the Lightning row in **Select payment method**, that amount is your sending capacity, not your full Lightning balance. The Home screen balance is unchanged.

Sending capacity is **before routing fees**, so leave room for the payment amount plus its fees. A payment below your sending capacity can still fail if there is no suitable route, not enough liquidity along the route, or other channel constraints. Increasing your maximum routing fee does not unlock your channel reserve.

## I'm having issues restoring my wallet

Read our documentation on [Backup and Recovery](https://docs.zeusln.com/for-users/local-wallets/embedded-lnd/backup-and-recovery#restoring-a-wallet). Please be patient and leave ZEUS running for at least 10 minutes after going through the restore process.

## Can I move on-chain funds to lightning or vice versa?

Yes, and you have two options.

The easiest is a **swap**, which moves funds between on-chain and lightning without opening or closing a channel. Go to `Menu` > `Swaps`. A **submarine swap** moves on-chain funds to lightning, and a **reverse swap** moves lightning funds on-chain. Swaps are performed without custody or counterparty risk.

The first time you use the service, ZEUS will have you create or import a 12 word **rescue key**. Back it up. It is what lets you recover funds from a swap that doesn't complete if you lose access to your device. Your swap history, along with refunds for swaps that didn't go through, lives under `Menu` > `Swaps`.

Swaps carry a service fee and an on-chain network fee, both shown before you confirm, and the provider sets a minimum and maximum swap amount. See our [Swaps](../../../swaps/intro.md) documentation for more, including our [swaps web portal](https://swaps.zeuslsp.com).

Alternatively, you can move on-chain funds to lightning by opening up a channel, and move lightning funds on-chain by closing a channel. This makes sense when you want the liquidity to persist as a channel rather than just moving a one-off amount.

## How are backups handled?

On-chain funds: You are presented with a 24 word seed phrase that you can back up at any time.

LN funds: By default we send encrypted (with your seed phrase) backups to our server, you can also do manual backups to our server or to your clipboard under `Menu` > `Settings` > `Embedded Node` > `Disaster recovery`.

Learn more on our [Backups and Recovery](https://docs.zeusln.com/for-users/local-wallets/embedded-lnd/backup-and-recovery) page.

## Where can I read more about Neutrino and the privacy that block filters provide when syncing ZEUS to the blockchain?

Here's a less technical explanation from [Bitcoin Magazine](https://bitcoinmagazine.com/technical/why-bitcoin-wallets-need-block-filters).

Here are more technical resources from [Bitcoin Optech](https://bitcoinops.org/en/topics/compact-block-filters/).

## Does ZEUS Pay work if you use another LSP or if you have your own channels set up?

Yes, but for best results, a 0-conf channel from OLYMPUS will work best because then you'll have a direct routing path from the service to your node.

There's a fixed routing budget and it can be tricky trying to redeem small amounts if OLYMPUS cannot find a cheap enough route to you.

## How do I open up a channel to the embedded node? The hostname isn't shown.

Please read our document on how to [Open a channel to the embedded LND node](https://docs.zeusln.com/for-users/local-wallets/embedded-lnd/open-channel-to-embedded-node).

## Simple Taproot Channels sound great. Is there any reason to not use them?

Simple Taproot Channels offer up better on-chain privacy and lower fees on channel closing. There are only two reasons you wouldn't want to use them:

1. They are new, and there still may be bugs in LND when using them.
2. Your counterparty doesn't support them. Even LND nodes have to explicitly opt into them, for now.

## Why do I have to enter in my Nostr nsec key when setting up a ZEUS Pay account?

You don't **have** to use your own Nostr key, but it does allow you, and people paying you, to reap the benefits of [Zaplocker attestation scheme](https://github.com/supertestnet/zaplocker#four-problems-zaplocker-solves).

The key will be used to sign:

- All of the hashes sent to the ZEUS Pay service
- The list of relays you provide to the service

When the sender attempts to pay you from a Zaplocker compatible wallet, like ZEUS, they will be able to the see if the payment request they are being served up is attached to the associated Nostr profile.

![ 500](../../../../static/img/zaplocker-verification.png)

Once paid, the sender will then use the relay list to broadcast the attestation. You'll be able to check it in ZEUS by clicking the Nostrich icon next to your payments.

Lastly, you can also opt to receive your ZEUS Pay notifications via Nostr DM, instead of push notifications. They will be sent to the Nostr account of the nsec you profile.

The nsec will never leave your ZEUS wallet.

## I've previously installed ZEUS, and now I can't install the Android package from your website / GitHub. What's going on?

Many Android systems do not allow you to install app upgrades from sources that aren't where you initially downloaded and installed it from. Unfortunately, you'll have to uninstall and reinstall the new version. Be aware, this will clear out your settings so make sure you have backups of your seeds and/or connection strings.

## Help! My wallet balance has disappeared!

### What's happened?

#### If it's on-chain funds that have gone missing

ZEUS uses Neutrino block filters to fetch on-chain information in private manner. Sometimes your wallet can get out of sync with the default Neutrino peers.

#### If it's lightning funds that have gone missing

It is possible that your lightning channel has been closed. You will receive the funds on-chain once the channel has been closed.

### What should I do?

#### If it's on-chain funds that have gone missing

First let's audit the Neutrino peers ZEUS connects to to get block filter data. To check your Neutrino peers, go to `Menu` > `Settings` > `Embedded Node` > `Peers` > `Neutrino Peers`. You can hit the stopwatch icon next to each peer to check its ping time. Lower is better. Ideally your peers have a ping time under 200ms. Under 1000ms should still also be acceptable. You should have at least two good Neutrino peers.

If you're looking for a Neutrino peer. Here are some we have vetted, in different regions:

```
btcd1.lnolymp.us | btcd2.lnolymp.us - US region
btcd-mainnet.lightning.computer - US region
uswest.blixtwallet.com (Seattle) - US region
node.eldamar.icu - US region
noad.sathoarder.com - US region
bb1.breez.technology | bb2.breez.technology - US region
neutrino.shock.network - US region
europe.blixtwallet.com (Germany) - for EU region
sg.lnolymp.us - Asia region
asia.blixtwallet.com - Asia region
```

More Neutrino nodes can be found on [Bitnodes.io](https://bitnodes.io/nodes/?q=NODE_COMPACT_FILTERS) marked with feature `NODE_COMPACT_FILTERS`.

Another approach is to uncheck `Connect only to the specified peers`, restart the app, and try another rescan. This will allow your ZEUS wallet node to find new peers to connect to automatically.

If you have your own remote node, you may also want manually add it in the Peers list. You can [use this guide to enabled 'Neutrino mode' in Bitcoin Core](https://docs.lightning.engineering/lightning-network-tools/lnd/enable-neutrino-mode-in-bitcoin-core). BTCD has Neutrino on by default.

If changing your Neutrino peers and restarting the app fails to correct the balance, you should try doing a rescan by going to `Menu` > `Settings` > `Embedded Node` > `Advanced` > `Rescan wallet` and restarting the app. Please leave the app running in the foreground for up to 15 minutes to complete the process. During the rescan process you will not be able to full use the app - for example, you will not be able to generate invoices. You can follow the rescan process by following the LND logs at `Menu` > `Settings` > `Embedded Node` > `LND Logs`.

As a last resort, you can always pull your on-chain wallet into the [Sparrow](https://sparrowwallet.com/) desktop wallet, [using these instructions](https://docs.zeusln.com/for-users/local-wallets/embedded-lnd/backup-and-recovery#can-i-recover-my-zeus-onchain-wallet-into-other-wallet-applications).

#### If it's lightning funds that have gone missing

Go to the Channels view by hitting the icon in the bottom right corner of the main view. Use the three tabs at the bottom to switch between Open, Pending, and Closed channels. Mutually closed channels should return to your on-chain balance once they settle on-chain. Force closed channels can take up to two weeks to return to your on-chain wallet. These channels will appear in the Pending channels list until settled.

## Why does Network Info show thousands of zombie channels?

LND keeps an index of closed and inactive channels ("zombie channels") so it does not re-process old gossip for them. That index only grows over time, so seeing tens of thousands of zombie channels under `Menu` > `Network Info` is normal and does not indicate a problem with your node or cause payment failures.

If you are having trouble sending payments, follow the steps in [I'm having problems making a payment / I can't find a route](#im-having-problems-making-a-payment--i-cant-find-a-route) instead, starting with `Reset payment routing profile`.

## My channels are showing as offline. How can I get them to show as active again?

This typically happens when either the blockchain headers or lightning network graph is out of sync, or the RPC server is having issues starting up. To resolve this, try the following steps one at a time. After each step, check if the issue is resolved before moving on to the next. Please note: None of these steps lead to loss of any data, such as payment history, notes, wallet configurations, or other settings.

1.  Pull down on the channels list to refresh it. If channels still show as offline, leave the app running for about 10 minutes. Sometimes the RPC server just needs time to start up.

2.  Go to `Menu` > `Settings` > `Embedded Node` > `Advanced` and press the button labeled `Stop LND and delete Neutrino files`, then restart the app. This will resync your blockchain data.

3.  Go to `Menu` > `Settings` > `Embedded Node` > `Express Graph Sync` and enable the second toggle labeled `Reset express graph sync on startup`, then restart the app. This will resync your lightning network graph data.

4.  If your channels are still not showing as online after performing steps 1-3, your wallet may be rescanning. You can follow progress under `Menu` > `Settings` > `Embedded Node` > `LND Logs`. Look for logs with text 'Rescanning through' and 'Rescanned through'.

## I'm having issues syncing. Sync is either stuck or won't start. What can I do?

For sync issues we recommended going through your Neutrino peer list and removing all the peers with high ping times. &lt;200ms is optimal. &lt;1000ms should still work. To access the Neutrino peers list, go to `Menu` > `Settings` > `Embedded Node` > `Peers` > `Neutrino`.

If issues persist, reset the Neutrino data by pressing `Stop LND and delete Neutrino files` under `Menu` > `Settings` > `Embedded Node` > `Advanced` and restart the sync from scratch.

## I restored my 24 words in ZEUS and my funds are still not showing up. Where are they?

During a restore, all on-chain funds should appear after the restore process has completed. However, funds on lightning have to go through the force close process, which typically takes 3 days after the close transaction confirms on-chain.

You should be able to see your pending close channels by going to the `Channels` view (the second icon from the right in the wallet navigation bar on the bottom of the main view), and tapping on the header to cycle between Open, Pending and Closed channels. If your previously open channels don't appear, go to `Menu` > `Settings` > `Embedded Node` > `Disaster recovery` and trigger a recovery by pressing `Initiate disaster recovery from Olympus` or by going to `Initiate advanced disaster recovery from Olympus` and manually selecting a backup to restore from.

For more details, visit our page on [Backup and Recovery](https://docs.zeusln.com/for-users/local-wallets/embedded-lnd/backup-and-recovery/).

## I'm having issues broadcasting on-chain transactions. They are either disappearing from my wallet or not showing up on a block explorer.

This is indicative of a sync issue.

Firstly, if you see the outgoing on-chain transaction under the `Activity` view you can press the `Raw transaction Hex` label and manually broadcast the TX by hitting `Broadcast to Mempool.space`. This will send the transaction directly to a popular block explorer. If it returns error `{"code":-25,"message":"bad-txns-inputs-missingorspent"}` - this means that you have sync issues.

To remedy this, go through your Neutrino peer list and removing all the peers with high ping times. &lt;200ms is optimal. &lt;1000ms should still work. To access the Neutrino peers list, go to `Menu` > `Settings` > `Embedded Node` > `Peers` > `Neutrino`. Once you have reconfigured your peers, restart the app. To remove errant, invalid, transactions and fix any issues with your displayed balance, go to `Menu` > `Settings` > `Embedded Node` > `Rescan` and restart the app. The process should take 5-10 minutes. You can follow along with the process under `Menu` > `Settings` > `Embedded Node` > `LND Logs`.
