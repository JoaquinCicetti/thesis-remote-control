# Thesis remote control

A phone remote for the slides of my final project in electronic engineering, written for the defence in December 2019. The project was the automation of a combustion engine test bench.

Scan the QR code on the title slide and the phone becomes a clicker: next, previous, a button that steps the animations inside a slide, and a slider that jumps straight to any slide. Every phone that joined showed up as a small icon on the title screen.

| Repository | What it is |
| --- | --- |
| [thesis](https://github.com/JoaquinCicetti/thesis) | The acquisition app, its browser simulator and the docs |
| [thesis-presentation](https://github.com/JoaquinCicetti/thesis-presentation) | The slides |
| **thesis-remote-control** | This relay and the remote page |

It is kept as it ran on the day. The slides are published without it and work with the keyboard; the docs explain the idea in more detail: [How the presentation worked](https://thesis.joaquincicetti.com.ar/presentation).

## How it works

One laptop ran this server, the projector showed the slides from it, and the phones joined the same Wi-Fi.

```text
 phone (/control)                 laptop                         projector
 ────────────────           ─────────────────────           ──────────────────
 next / back     ─command─▶                      ─command─▶  follows the arrow
 step animation  ─iterate─▶   socket.io relay    ─iterate─▶  advances the slide
 slider          ─shortcut▶      port 3002       ─shortcut▶  jumps to slide N
 slide title  ◀──update────                      ◀─update──  reports each change
 slider range ◀──count─────                      ◀─count───  says how many slides
 phone icons                  counts clients     ─devices─▶  draws one per phone
```

- **The relay knows nothing about slides.** Every event a client sends is broadcast to every other client (`socket.broadcast.emit`). The presentation and the phones agree on the event names; the server only counts connections.
- **The QR code needs the laptop's address.** The server reads its LAN IP with the `ip` package and writes it into the HTML it serves: the remote page gets it as the socket.io URL, and the slides get it in `window.serverIP`, which they turn into the QR code `http://<ip>:3002/control`.
- **No accounts, no pairing.** Anyone on the network who scanned the code could drive the slides. For a room of examiners on a private network that was the point.

## Events

| Event | From | Payload | Meaning |
| --- | --- | --- | --- |
| `command` | phone | `{ command: 'next' \| 'back' }` | Go to the next or previous slide |
| `iterate` | phone | none | Step the animation inside the current slide |
| `shortcut` | phone | `{ index }` | Jump to slide `index` |
| `update` | slides | `{ slide, index }` | The slide changed: the phone shows its name and moves the slider |
| `count` | slides | number of slides | Sets the slider's range when a phone joins |
| `new user` | server | none | A client joined: the slides answer with `count` |
| `devices` | server | number of phones | The slides draw one phone icon per remote |

## Run it

It is the original 2019 code: Express 4, socket.io 2 and TypeScript 3.7, last run on Node 12.

```sh
yarn install
yarn dev    # remote at http://<lan-ip>:3002/control, relay on the same port
```

`src/routes/presentation.ts` serves the slides from `../thesis-presentation/build`, so clone both repositories side by side and build the slides first. Open them at `/thesis-presentation/` with the trailing slash, or open the slides from their own dev server with `?remote=<lan-ip>`.

## Files

- `src/app.ts`: the Express app and the socket.io relay.
- `src/routes/control.ts`: serves the remote page with the address filled in.
- `src/routes/presentation.ts`: serves the slides with the address filled in.
- `src/public/index.html`: the remote itself, plain HTML and the socket.io client.
