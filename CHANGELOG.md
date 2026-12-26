# Changelog

## 1.11.5 – 2026-12-26
Same changes as MultiHero Android 1.11.5.
- **Every enemy fighter can pick up and use items.** For eleven of them (joker, pig, alien, foot clan, shredder, thug, red
  horns, bowser, thief, turtle, venom) ATTACK on top of an item was only one more attack. Now they pick it up, throw it,
  swing the club, shoot the guns and use the medkit like the normal characters.
- Joker's bombs and the alien's acid no longer make the item in the hand disappear.
- Online: Bayu and the enemy fighters need 1.11.5 for everybody in the room. The normal characters still play together
  with older versions.
- Fixed: a player with an older version could still pick an enemy fighter in a room with a newer version. The other screens
  showed a different fighter and the match went "out of sync" (also between 1.11.3 and 1.11.4). From now on these fighters
  are locked for both sides unless the versions match.

## 1.11.4 – 2026-12-25
Same changes as MultiHero Android 1.11.4.
- **BLOCK works for every enemy fighter.** Pig, alien, foot clan, red horns, bowser, thief and turtle could not block at all:
  the button started an attack or did nothing. They now hold their guard like the normal characters.
- **BLOCK + left / right is a dodge** for every enemy fighter instead of an attack.
- Fixed: the **JUTSU** button did not work for alien, foot clan and bowser.
- CPU opponents in VS use both too. The enemies you meet in Adventure are unchanged.
- Online: Bayu and the enemy fighters need 1.11.4 for everybody in the room. The normal characters still play together
  with older versions.

## 1.11.3 – 2026-12-25
Synced with MultiHero Android 1.11.3 (from 1.8.0). Details of every step: changelog of the
[Android port](https://github.com/richardyusan/multihero-android/blob/main/CHANGELOG.md).
- **Rollback netcode**: your own buttons work after 0-5 frames instead of 3-12. The game guesses what the others do
  until their input arrives and corrects itself. Used when everybody in the room has 1.10 or newer (PC, Android,
  browser), otherwise the old lockstep. The match screen shows the delay of your own buttons ("input N ms").
- **New fighter BAYU** and **12 playable enemies** (CHEATS or Options), with their own rising attack, down + special, throw
  and jutsu. Online they need 1.11.3 for everybody in the room.
- **Epic Online Services removed**: the "epic online" button, `net_eos.cpp`, `tools/setup_eos.py`,
  `tools/fetch_android_deps.py`, `config/online.local.cfg.example` and the EOS steps of the build scripts. The downloads
  are half as big. Online play uses the online servers; an old `online.cfg` with `backend = eos` opens them too.
- **Credits** screen, better last boss (Venom), Thug and Shredder.
- Touch screens (Windows tablets): the new controls of the Android version, sized by the real size of the screen, Options >
  button size.
- Fixed: a player in slot 1 who left an online match took the control away from the others.
- Fixed: "needs 1.11.3" in the fighter picker ran over the tiles next to it.
- Tested: Windows build (in Wine), Linux build and browser in one match, on the live server and with artificial delay
  (20-60 ms one way): identical game state on all three; a player whose program was closed is taken over by the CPU.
- `server/lobby_server.py` (own server): at most 500 connections, a client that does not read is disconnected instead of
  filling the memory, and odd numbers or too long lines no longer raise an error.

## 1.8.0 – 2026-11-04
- **MULTIPLAYER ONLINE opens the online servers** (Cloudflare Worker, the same rooms as the web version and
  MultiHero Android 1.8.0): 4 servers (Asia Tenggara, Asia Timur, US, Eropa) with ping and players online, 3 public
  rooms per server, private rooms with a code, recent rooms. PC, phone and browser players play together.
- Lobby buttons: **server** (server picker), **epic online** (Epic Online Services lobby; **online servers** switches
  back), **name**; **enter room code** opens a keypad (typing on the keyboard works too).
- Fixed: two mouse pointers (the system cursor and the game's own) over the game window. The system cursor is now
  hidden over the window, also when it is not full screen.
- New WebSocket + TLS client (`runtime/net/ws_client.cpp`, Mbed TLS 3.6, built-in root certificates).

## 1.7.0 – 2026-11-04
- **CHEATS** page in the main menu with ON/OFF items you can click (mouse, keyboard, touch, pads):
  INFINITE HEALTH, INFINITE JUTSU (Adventure mode) and UNLOCK ALL CHARACTERS + MAPS.
- Online: a notice when a player leaves the room during a match (the CPU takes over that fighter, all players
  agree on the same frame so the match stays in sync), and a status bar with every player's connection light
  (P1–P4) and ping.
- Online room: the stage is chosen from a grid with small pictures of every stage, like the character picker;
  the chosen stage is shown as a small picture for everyone.

## 1.6.0 – 2026-11-03
First release of MultiHero for Windows and Linux, based on the MultiHero Android port 1.6.0
([richardyusan/multihero-android](https://github.com/richardyusan/multihero-android)).
- Windows x64 (MinGW-w64) and Linux x64 builds with SDL2: resizable window with sharp scaling, Alt+Enter full
  screen, sound, keyboard, mouse, touch screens.
- Real-time online multiplayer with Epic Online Services, crossplay with the Android version (identical game
  state on x86-64 and ARM64 tested with checksums).
- Up to 4 game pads, each its own player (also in the menus).
- Everything of the Android 1.6.0 port: online room with character / lives / stage choice, adventure cheats,
  fixed enemies (Venom, Shredder, Thug, Pig).
