# tetra-watch

A Garmin watch and an Android phone as a remote for a Motorola TETRA terminal. The watch is a Connect IQ app. The phone owns the PEI session over Bluetooth SPP and is the Connect IQ companion for this app. This repository is not the CPS or codeplug work.

## Watch

The app has to be in front. Button presses on the watch face are not delivered to it.

One screen:

- Selected talkgroup, shown as a GSSI until a name table exists.
- The call in progress and who is talking, or idle.
- Up and down move through a short list: the selected group, the scanned groups, and a few recent selections.
- Start selects the highlighted group.

The alarm is three rapid presses of Back. One Back still leaves the app: the first press opens a short window, and two more presses inside that window send the alarm and cancel the exit. Back does not open a menu.

## Phone

The companion is registered for this Connect IQ app. It keeps the AT session. M-Radio Control has to be disconnected while this session is open.

On connect the phone reads `AT+CTGS?`. It then follows the unsolicited lines `+CTGS`, `+CTICN`, `+CTOCP`, `+CTCC`, `+CTXG`, and `+CTCR`. Selecting a group is `AT+CTGS=1,<gssi>`.

The phone sends the watch three fields: selected GSSI, call state, and the talking party. The watch sends back a GSSI to select, or the alarm token. A phone that connects during a call has not seen the setup, so the call line stays empty until the next event.

The alarm command is still a probe. First candidate is the PEI emergency key, `AT+CTKST` with key name 2.

PTT, SDS, and operating-mode changes are out of this version.
