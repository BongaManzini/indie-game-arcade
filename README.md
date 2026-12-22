# Indie Game Arcade

**Discipline:** Game Development

A collection of browser-based deduction, trivia, and loadout games written in vanilla JavaScript with no build step or external game engine. All games launch from the main hub (`index.html`) or run standalone from their own subdirectories, sharing character catalogs, procedural Web Audio sound effects, and peer-to-peer multiplayer.

Live demo: https://bongamanzini.github.io/indie-game-arcade/

## Games

- **Connect 5!** (`connect5/`) — Given a character and five raw stats or numbers, figure out the milestone behind each number before hitting three strikes. Supports solo speedrun and 2-player pass-and-play.
- **Zero Tempo Imposter** (`impostor/`) — Social deduction where every player sees the secret character except the Imposter. Players give one-word clues, vote on who is faking it, and the Imposter can attempt a last-second steal guess. Playable solo vs bots, pass-and-play, or over LAN/online via WebRTC room codes.
- **Scale Versus** (`scale/`) — Hot-and-cold proximity game against a rival AI. Each guess returns a 1–100 score based on domain, squad, and character traits.
- **Crucible: $15 Draft** (`crucible/`) — Draft a four-socket loadout within a $15 budget and run simulated category-based encounters with synergy bonuses.
- **60s Speedrun** (`sieve/`) — Rapid binary-elimination 20-questions mode against a 60-second timer.

Individual games are also directly accessible on GitHub Pages under `/connect5/`, `/impostor/`, `/scale/`, `/crucible/`, and `/sieve/`.

## Features

- **Shared category packs (`shared/categories.js`)** — Switch across five pop-culture categories: Anime & Manga (Luffy, Goku, Naruto, Gojo, Levi, Tanjiro, Zoro, Sukuna), Movies & Cinema (Darth Vader, The Joker, Tony Stark, Harry Potter, Neo, John Wick, Thanos), Video Games (Master Chief, Kratos, Super Mario, Geralt of Rivia, Steve, Doom Slayer, Sonic), Sports & Football (Lionel Messi, Cristiano Ronaldo, LeBron James, Michael Jordan, Usain Bolt, Lewis Hamilton), and Music & Hip-Hop (Eminem, Michael Jackson, Drake, Kendrick Lamar, Tupac Shakur, Kanye West).
- **Serverless multiplayer (`shared/multiplayer.js`)** — Uses PeerJS WebRTC DataChannels with 4-character room codes (such as `TEMPO-7K2X`) so the host can send secret roles privately and sync clues and votes peer-to-peer. Falls back to the browser `BroadcastChannel` API for local tabs, and includes a privacy curtain screen for single-device pass-and-play.
- **Procedural audio** — Synthesizes sound effects in the browser via the Web Audio API (`AudioContext`) instead of loading audio files, including proximity pitch sweeps (200Hz–800Hz), sawtooth wave buzzers, and C5/E5/G5/C6 major arpeggio victory chimes.

## Stack

- Vanilla JavaScript (ES6)
- HTML5 / Canvas 2D
- Web Audio API (`AudioContext`)
- WebRTC DataChannels (PeerJS) and `BroadcastChannel` API

## Running locally

There are no dependencies to install or build scripts to run. Serve the repository root over HTTP so browser modules and iframe embedding work properly:

```bash
python3 -m http.server 8080
```

Then open `http://localhost:8080` in your browser.
