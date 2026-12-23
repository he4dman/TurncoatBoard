<div align="center">

# TurncoatBoard

**English** · [日本語](README.ja.md)

**Every disc can turn.**

Reversi in a single HTML file. Play against the CPU, a friend on the same screen, or online with a room code.

A personal side project by he4dman. No account, no installation.
Open the file and play.

[![Version](https://img.shields.io/badge/version-v1.6-blue)](https://github.com/he4dman/TurncoatBoard/releases/tag/v1.6)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Live Demo](https://img.shields.io/badge/demo-GitHub%20Pages-orange)](https://he4dman.github.io/TurncoatBoard/)

### [TRY IT ONLINE](https://he4dman.github.io/TurncoatBoard/) &nbsp;·&nbsp; [DOWNLOAD THE RELEASE](https://github.com/he4dman/TurncoatBoard/releases/latest)

![TurncoatBoard](docs/screenshots/turncoatboard.png)

</div>

## Highlights

- **Three Ways to Play**: VS CPU, Local 2P on one screen, and P2P Online
- **Room Code and Password**: six characters to join, optional password
- **In-Game Chat**: quick reactions and messages beside the board
- **Checked Moves**: online moves are validated, not taken on trust

## What Is New

- **Renamed and moved:** this game retired from its old bundle and now lives
  in its own personal repository as TurncoatBoard. The game itself is unchanged
  apart from the name and the update-check target, and saved data from the
  old version carries over in the same browser.

## Getting Started

### Option 1: Play Online

Open the [live demo](https://he4dman.github.io/TurncoatBoard/) and play.

### Option 2: Download and Play Locally

Download `TurncoatBoard.html` from the
[latest release](https://github.com/he4dman/TurncoatBoard/releases/latest) and open
it in a modern browser. The file is self-contained and works offline for
solo and local play.

## How It Works and Privacy

Online rooms are peer to peer, using PeerJS signaling to connect browsers
directly. There is no game server and no account. Share the room code with
the people you want to play with.

- **Internet is required for online rooms**, for the signaling connection.
  Solo and local play work fully offline.
- **Your IP address is visible to the other players** in your room, as with
  any direct peer-to-peer connection. Share codes only with people you trust.
- **The host browser runs the room.** If the host leaves, the room ends.

Nothing is uploaded anywhere. Saved data stays in your browser on your device.

## Known Limitations

- Online rooms need an internet connection for PeerJS signaling
- Two-device online play has not been verified on real hardware yet
- Saved settings live in the browser. Clearing site data deletes them

## License

MIT. See [LICENSE](LICENSE). Embedded libraries keep their own licenses.
