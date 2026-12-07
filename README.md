# CELL

A living-room launcher for the [MiSTer FPGA](https://github.com/MiSTer-devel/Main_MiSTer/wiki), made for CRT TVs.
Games, your own movies and TV, and music from the SD card, all in one controller-driven interface. It draws straight
to the MiSTer's framebuffer at 640x240 (a 15 kHz CRT signal, 4:3, 2:1 pixels), so the type and art are designed for
tall pixels. The look is an original "Chrome Bubble" style: drifting green fog with film grain, lime-to-pink-to-blue
chrome titles, pill tabs and glossy gradient frames.

CELL is **free to use**. This is a binary-only download: there is no source code.

| | |
|---|---|
| ![Games: Continue shelf with box art](docs/games.png) | ![More like the last game played](docs/more-like.png) |
| ![Movies](docs/movies.png) | ![TV episodes](docs/tv.png) |
| ![Shelf list](docs/shelves.png) | ![Music from the SD card](docs/music.png) |

(Screenshots from the desktop preview with a light scanline treatment.)

## What it does

- **Games** in shelves: Continue, Favorites, More Like This (based on the last game you played), Recently Added,
  Essentials, one shelf per system, plus curated ones built from your library (genres, eras, co-op, franchises, hidden
  gems...). Box art in the hero, a screenshot, logos in the strip, **Surprise me**.
- **Video output presets** in Settings: 15 kHz RGB/SCART, 15 kHz component, 480p component, S-Video, composite, HDMI,
  HDMI to CRT (direct video) and VGA monitors. Every switch asks "Keep this picture?" and goes back by itself after
  15 seconds; holding SELECT + START for 5 seconds steps through the modes if the screen is blank.
- **Movies, TV and music** pages (resume points, Continue Watching, auto-play next episode, albums with covers),
  built by the setup program (version 1.1 and newer) from `media/dvd` and `media/music` on your card; see below.
- **Sleep timer**, a screensaver, favourites, beaten/watched marks, **hide** anything you never want to see (nothing is
  deleted), a **shelf picker** and **letter jump** on long lists.
- **Controller-aware button names**: A/B/X/Y on Nintendo-layout pads, Cross/Circle/Square/Triangle otherwise.
- **Screen off when idle** (1.2): after 30 min unused the picture goes dark and the video signal stops; any button wakes it.
- **Bluetooth pairing screen**, controller list and a scanlines / screen-margins settings page.

## Requirements

- A MiSTer with its normal Linux side (stock Main_MiSTer, SD card with a `linux` folder). A 15 kHz CRT is the
  intended screen, but any display works: the picture is just 640x240.
- Your own games in the usual MiSTer folders (`games/SNES`, `games/NES`, `games/MegaDrive`, `games/PSX`, ...).
- A Mac, Windows PC or Linux PC for the one-time setup, with the MiSTer's SD card in it or the MiSTer on your network.
  An internet connection for the cover art (optional, but it looks much better).

## Quick start

1. **Download** the `cellsetup` program for your computer (`cellsetup-mac-arm64` or `cellsetup-mac-intel`, `cellsetup.exe` or `cellsetup-linux`).
   It already contains the launcher. (`CELL-mister.zip` is the same launcher on its own, for installing by hand: unzip it
   into the root of the SD card.)
2. **Double-click `cellsetup`** and answer the questions (it asks where your MiSTer is, and whether to download art).
   On a Mac the first time: right-click the file, choose **Open**, then **Open** again (it is not signed with an Apple
   developer certificate). On Windows, if SmartScreen warns you, choose **More info** then **Run anyway**.
3. **Put the SD card back in the MiSTer** and switch it on. CELL starts by itself.

Command line, if you prefer:

```
cellsetup all --sd /Volumes/MISTER          # SD card in this computer (E:\ on Windows)
cellsetup all --mister MiSTer.local         # over the network (asks for the MiSTer's root password, default 1)
```

`cellsetup` only looks at your game folders: it never reads, changes or deletes your games or saves. It writes into
`/media/fat/channel3` on the MiSTer and adds one line to `linux/user-startup.sh` (the original is saved next to it
first). Run it again any time you add games; it only downloads what is new. To stop CELL for good from the
MiSTer's shell: `touch /tmp/cell.stop`. To remove it, run `cellsetup uninstall` (below).

Other commands: `cellsetup scan|art|media|bake|install` run one step; `--video rgb15|ypbpr15|ypbpr480|svideo|cvbs|hdmi|hdmi_dv|vga31`
sets the TV connection CELL starts with (the guided mode asks); `--restart` starts CELL right away when installing over
the network; `cellsetup uninstall --sd <card>` (or `--mister <address>`) removes CELL's startup line and the
`channel3/cell` folder, and nothing else. Installing again is always safe: unchanged files are skipped and the startup
line is never added twice.

Games LaunchBox has no box art for (romhacks, homebrew, prototypes) get a simple generated cover (screenshot, system
band and title), so every game has a box.

### Movies, TV and music

Since setup version 1.1 (`cellsetup --version` shows it), `cellsetup all` and `cellsetup media` also look at your
videos and music:

- **Movies and TV**: put video files (mp4, m4v, mkv, avi, mov, mpg, ts, wmv, webm) under `media/dvd` on the SD card
  (or on a USB drive at `media/dvd`, when setting up over the network). Movies are recognised from names like
  `Title (Year).mp4`, `Title (Year)/Title (Year).mkv` or `Title.Year.1080p.BluRay.mkv`. Episodes from
  `Show/Season 1/Show S01E02 - Title.mp4`, `Show - 1x02.mkv` or `Show/Season 2/05 - Title.mp4`. Files called sample or
  trailer are ignored. The runtime is read from mp4/m4v/mov and avi headers (no other program needed); for other
  formats it is simply left out.
- **Music**: one folder per album under `media/music` (`Artist/Album/01 Song.mp3` or `Artist - Album/...`; mp3, flac,
  ogg, opus, m4a, wav). Artist, album, year, track numbers, titles and lengths come from the song tags (folder and file
  names are used when tags are missing). The cover is `cover.jpg` / `folder.jpg` / `front.jpg` in the folder, else the
  art inside the first song.
- **Art**: with internet access, setup asks Wikipedia for each new movie's and show's poster (the infobox picture)
  and a one-line description, at a slow, polite rate (one request every few seconds, so a few hundred titles take
  a while the first time; results are cached on your computer and never asked for twice). Anything without a poster, or
  with no internet (`--no-art`), gets a generated cover with the title, so every item has a picture. Posters and
  descriptions belong to their owners and Wikipedia's editors; they are only used for display on your own device.
- **What it writes**: `media/dvd/local.json` (the movie list; an older copy of yours is saved next to it first),
  `media/music/<album>/album.json`, and the baked art and lists in `channel3/cell/media`. Your video and music files are
  never changed. Run setup again after adding files: only new titles are looked up.

CELL's lists hold up to 200 movies, 48 shows (64 episodes each) and 160 albums (64 songs each); setup tells you if it
had to leave some out. Plex is not part of this download.

## Controls

| Button | Does |
|---|---|
| Left / Right | previous / next item in the strip; scrub in a video; hold for letter jump on long lists |
| Up / Down | change shelf (games) or episode (TV) |
| L1 / R1 | change shelf; change page (when on the tab row) |
| X / A (confirm) | play / launch |
| Circle / B | back; focus the tab row |
| Triangle / X | favourite (hold 0.7 s: mark beaten / watched) |
| Square | Surprise me (Games) |
| START | shelf picker (Games, Movies) |
| SELECT (twice) | hide the selected item |
| HOME (tap) | leave a game or video and come back to CELL |
| HOME (hold 3 s) | in a game: MiSTer's own OSD |

Names follow the connected controller (PlayStation or Nintendo layout). Settings has scanlines, screen margins,
controllers, pairing, library info, network, a sleep timer, screen off (15/30/60/120 min or never), hidden items and a restart.

## Troubleshooting

- **Blank or rolling screen after CELL starts:** the video mode does not match your TV. Hold **SELECT + START for 5
  seconds** on the controller to step through the video modes until the picture comes back, then pick the right one in
  Settings. You can also run `cellsetup install --video <mode>` again.
- **macOS says the program "cannot be opened":** it is not signed with an Apple developer certificate. Right-click
  the `cellsetup-mac-arm64` (or `-intel`) file, choose **Open**, then **Open** again. (If it was downloaded in a zip and is not executable, run
  `chmod +x cellsetup-mac-arm64` in Terminal first.)
- **Windows SmartScreen warns about an unknown publisher:** choose **More info**, then **Run anyway**.
- **"No known system folders":** your games must be in folders named like the MiSTer's own (`games/SNES`,
  `games/NES`, `games/MegaDrive`, `games/PSX`...). Use `--roms <folder>` to point at another folder with those names.
- **No cover art:** the art comes from internet servers (LaunchBox, libretro). If a server is down the step carries on
  without it; run `cellsetup all` again later and it fetches what is missing.
- **CELL does not start at boot:** check that `linux/user-startup.sh` on the card contains a line with `cell_run.sh`
  (run `cellsetup install` again to add it).
- **Updating:** download the new `cellsetup` and run it again with the same card. Your favourites, hidden items and
  progress stay. To go back to the stock MiSTer menu, run `cellsetup uninstall`.

## Credits

- Game metadata and box art: [LaunchBox Games Database](https://gamesdb.launchbox-app.com/). Screenshots, title
  screens and logos: [libretro-thumbnails](https://github.com/libretro-thumbnails). `cellsetup` downloads these for you
  from their servers on your own computer; none of it is included here, and no ROMs or media either.
- Fonts: [Unbounded](https://github.com/googlefonts/unbounded) and
  [Space Grotesk](https://github.com/floriankarsten/space-grotesk), SIL Open Font License 1.1 (see `OFL.txt`); Unbounded is also used for generated covers.
- [MiSTer FPGA](https://github.com/MiSTer-devel) and the cores it runs; mplayer from the MiSTer SAM script.
- The Chrome Bubble look is an original design; no console-maker artwork or logos are used.

See `LICENSE` for the terms of use of CELL itself.

## Tip jar

If it's useful to you, you can [buy me a coffee on Ko-fi](https://ko-fi.com/Y4G62AHO0A). It helps keep these projects going.
