# Podcherry

**Rip once. Play it on anything.** A free Mac app that rips your CDs and puts
them on your iPod or portable player, with the album art and tags right.

### ⬇️ [Download the latest version (.dmg)](https://github.com/Podcherry/podcherry-releases/releases/latest)

Free · no account · no tracking · macOS 12 or newer · Apple Silicon and Intel ·
signed and notarised by Apple · [podcherry.com](https://podcherry.com) ·
[Discord](https://discord.gg/JMawCXM6Q7)

## What it does

- **Rips CDs** to FLAC, ALAC (Apple Lossless), MP3 or Opus. Album and track
  names come from MusicBrainz, and the cover art is embedded in every file, plus
  a `cover.jpg` in each album folder.
- **Exports to the player you own.** Plug it in and open *Settings → Export to
  Player*. It copies your library to `Music/<Album Artist>/<Album>`, only adding
  what's new, and handles each player's quirks:

  | player | what Podcherry does |
  |---|---|
  | iPod running **Rockbox** | files as-is, a properly sized cover per album |
  | **Snowsky Echo Mini** | converts what it can't play, writes tags it reads (ID3v2.3), keeps "feat." tracks in their album |
  | any player or USB stick that shows up as a drive | a tidy `Music/Artist/Album` copy |
  | iPod on Apple's own firmware | detected; export coming (it needs Apple's database format, and it's being tested on real iPods first) |

- Keeps your **library** in plain folders and plays it, and plays podcasts too.

## Install

1. Download the `.dmg` from the [latest release](https://github.com/Podcherry/podcherry-releases/releases/latest).
2. Drag Podcherry to Applications and open it. It's notarised, so it opens normally.

It updates itself: when a new version is out, Podcherry offers to install it.
Every update is signed, and the app refuses any build that isn't.

## Help, bugs, requests

Ask in the [Podcherry Discord](https://discord.gg/JMawCXM6Q7) (`/help` answers
the common questions). For a bug, include your Podcherry version, macOS version,
Intel or Apple Silicon, and the CD drive or player involved.

---

This repository holds the release files and the update feed. Each release's
notes say what changed.
