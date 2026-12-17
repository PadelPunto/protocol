# Padel Punto Panel – Bluetooth protocol, version 1

How the Padel Punto watch app sends the score to the Padel Punto Panel tablet app.

## Connection

The tablet is a Bluetooth LE peripheral. The watch scans for it, connects and writes messages
into one characteristic.

| | |
| --- | --- |
| Device name | `PPP-` + code (see below) |
| Service | `e5f2a000-6b3c-4c2a-9f1e-7061646c7074` |
| Score characteristic | `e5f2a001-6b3c-4c2a-9f1e-7061646c7074`, write |
| Message | one JSON object, UTF-8 |

## Pairing

Zepp OS apps can only scan and connect, so the watch always starts the connection. Pairing
starts on the tablet:

1. The tablet app makes a 4-digit code once and keeps it, e.g. `4711`. It advertises as
   **`PPP-4711`** (device name in the scan response) and shows the code on screen.
2. "Uhr koppeln" on the tablet first scans 2.5 s for other tablets (`PPP-` + 4 digits, with the
   service UUID). If one already has this code, the tablet takes a new one that nobody nearby
   has. The new code is kept only once a watch is paired; otherwise the old one comes back.
3. Then the pairing window opens for 60 seconds: the name becomes **`PPP-4711+`**.
4. "Koppeln" on the watch scans up to 15 s and takes the first device named `PPP-` + 4 digits +
   `+`. It connects and writes one pair message into the score characteristic:
   `{"v":1,"e":"pair","k":"a1b2c3d4","dn":"Amazfit Bip 6","n":27}`. `k` is the watch's key
   (8 characters 0–9, a–z, made once on the watch and kept), `dn` the watch name for the tablet
   screen, `n` a check number 10–99, new for each pairing. A pair message without `n` is refused.
5. The watch disconnects and shows `n` big. The tablet drops the `+` from its name and shows `n`
   with "Passt" and "Nein". "Nein" drops the message and opens the window again (`PPP-4711+`).
   Without an answer the window closes when its 60 seconds are over.
6. "Passt" keeps `k` (and the code), shows "Bip 6 gekoppelt" and answers in the name, as the watch
   can only scan and write: for 30 s the tablet is **`PPP-4711=27`** (`=` + the check number `n`),
   then `PPP-4711` again.
7. Meanwhile the watch scans for the answer (up to 62 s). Only `PPP-4711=` + its own `n` makes it
   remember the code. `PPP-4711+` (seen more than 4 s after the pair message, when the old
   advertisement is over) means "Nein"; no answer means not paired. "Nein" on the watch stops
   waiting. A watch that was paired before keeps that tablet in all these cases.

From then on the watch only connects to `PPP-4711` (also with `+` or `=27`), and the tablet only
takes messages from the paired key: every score message carries `k`. A score message with another
key (or with no watch paired) is answered with a write error (GATT status 8), so a watch that was
unpaired on the tablet, or replaced by a newer pairing, shows it is not connected instead of
staying green.

## Message size

The watch keeps the default MTU, so one packet carries 20 bytes. Longer messages are sent as
prepared writes and put together by the tablet. One message must stay within 512 bytes (the
largest value of a GATT characteristic); the longest score message, with two 8-character names
and two tiebreak sets, is about 310 bytes. Messages up to 300 characters were tested on an
Amazfit Bip 6.

## When the watch sends

- on every change of the score: a point, an undo
- once right after connecting (`e: "sync"`), so the panel is up to date at once; a new match
  arrives this way too, with a new `id`

Every message carries the **whole score**, not just what changed. A lost message or a
reconnect is fixed by the next one, undo needs nothing special, and the scoring rules stay on
the watch: the panel only shows what it gets.

## Message

Example: second set, 4:3 in games, 40:40 with golden point, team 1 serves.

```json
{"v":1,"id":1761951130,"e":"point","w":null,
 "n":["SMASHERS",""],"c":[0,1],
 "p":["40","40"],"g":[4,3],"s":[{"g":[6,4]}],"sv":0,
 "h":{"k":"golden"},"t":3130,
 "r":{"m":"golden","b":3,"gs":6,"d":"set"},"k":"a1b2c3d4"}
```

Teams are always indexed `0` (team 1) and `1` (team 2).

| Field | Meaning | Values |
| --- | --- | --- |
| `v` | format version | `1` |
| `id` | match id (start time in seconds); a new id means a new match | number |
| `e` | what just happened | `point`, `game`, `set`, `match`, `switch` (change of ends), `undo`, `sync`, `end` (ended on the watch: the clock stops), `leave` (left for later with "Verlassen": the clock stops until the next message) |
| `sw` | `1` when the players change ends now, also if `e` is `game` or `set`; left out otherwise | `1` |
| `w` | winner of the game, set or match in `e` | `0`, `1`, `-1` (draw), `null` |
| `n` | team names; an empty name means the default: the team color from `c` in capitals, in the panel's language ("GRÜN", "BLUE", "NARANJA"), as the watch calls the team | `[string, string]` |
| `c` | team colors, index as in Padel Punto | `0` green, `1` blue, `2` orange, `3` pink, `4` purple, `5` red, `6` cyan, `7` white |
| `p` | points as shown on the watch; messages without a valid `p`, `g` or `s` are dropped | `0`, `15`, `30`, `40`, `AD`; numbers in a tiebreak |
| `g` | games in the running set | `[number, number]` |
| `s` | finished sets, in order | `{"g":[6,4]}`; with tiebreak `{"g":[7,6],"t":[7,4]}`; match tiebreak `{"t":[10,8],"m":1}` |
| `sv` | serving team | `0`, `1` |
| `h` | hint, as a key the panel translates; `null` if none | `{"k":"deuce"}`, `{"k":"deuceN","n":2}` (star point mode), `{"k":"golden"}`, `{"k":"star"}`, `{"k":"tb"}`, `{"k":"mtb"}` |
| `t` | match duration in seconds; the panel counts on by itself | number |
| `r` | rules | `m`: `adv`, `golden`, `star`; `b`: best of `1` or `3`; `gs`: games per set `4` or `6`; `d`: deciding set `set`, `noTb`, `mtb7`, `mtb` |
| `k` | key of the sending watch, as in its pair message; the tablet drops messages from other watches | 8 characters 0–9, a–z |

## Rules for the panel

- Ignore fields you don't know. New fields can be added in version 1 without breaking older
  panels; only a change that older panels would show wrongly raises `v`.
- Show a message with a higher `v` than you know as far as you can. It should also say that the
  app should be updated (Padel Punto Panel 1.0.0 does not do this yet).

## Not sent

Heart rate (personal), the serve side and watch settings such as voice or volume.

## Later

- training (Americano, race to a target) with its own view on the panel
- court time ("court ends in 12 min")
