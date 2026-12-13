# DaTArrest

An exploit for Rock Band Blitz's DTA scripting engine discovered and exploited
by ihatecompvir and Emma / InvoxiPlayGames.

More implementations, details and payload builder to come!

## Payloads

### Bad Update hypervisor exploit

Downloads, details and more information available on the
[Xbox360BadUpdate repo](https://github.com/Grimdoomer/Xbox360BadUpdate).

Also included as part of the
[PeerPressure softmod](https://github.com/Grimdoomer/Xbox360PeerPressure)
installer package.

[Exploit writeup](https://icode4.coffee/?p=1081)

### IPTVHaxx hypervisor exploit

For retail Xbox 360s running version 17559. A release package complete with an
up-to-date build of XeLL Reloaded is available on the
[releases page](https://github.com/RBEnhanced/DaTArrest/releases).

This loads `/xell.bin` from the root of the USB drive and executes it.

[Exploit writeup](https://github.com/InvoxiPlayGames/x360-research/blob/master/exploits/iptv_session_key_overflow.md)

## Troubleshooting

If either of the payloads aren't working:
* Make sure that only 1 USB device - the one with the exploit - is connected.
* Delete the Rock Band Blitz Library File (on all drives) before trying to run it.
* Offload all Rock Band DLC onto a different external drive and leave it
  disconnected while running the exploit.

## TODO

[ ] Clean up payload generator
[ ] Make other fun, useful payloads
[ ] Support versions below 17559
[ ] Public source release
