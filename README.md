# Snake

An AR game for fpvOS goggles, made with [fpvOS ModKit](https://github.com/gehee/fpvOS_modkit) 2.

![Snake](cover.jpg)

**How it is played:** Take the pellets. The way you flew stays behind you as a tail, longer with each one: fly into it and the run is over. Over or under it is fair. It cannot see trees, wires or people.

**Runs on:** Caddx Ascent VRX Pro (fpvOS with ModKit 2).

**It comes with fpvOS:** there is nothing to put on. A newer version is released here, and the fpvOS Companion offers it
as an update.

**Make your own from it:** give it another `id` and `name` in `mod.json` first. `main.luau` starts the game, the other `.luau` files are its parts; `mod.json` says what it is and its options; `sounds.json` its sounds; `assets/` its own models and pictures (made by kestrel-gnd's `tools/mods2/make_snake.py`).

A mod cannot see trees, wires or people. Fly where it is safe and allowed.

MIT licence (`LICENSE`).
