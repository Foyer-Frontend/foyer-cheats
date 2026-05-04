# foyer-cheats

Per-system cheat packs for [foyer](https://github.com/foyer-frontend/foyer)
on Nintendo Switch.

This repo doesn't host any cheats of its own. CI clones
[libretro/libretro-database](https://github.com/libretro/libretro-database)
on every release tag, slices the `cht/` subtree into one zip per
foyer-supported system, and publishes the result. The split-by-system
layout lets users install cheats only for the consoles they actually
play, instead of pulling the full ~250 MiB upstream catalogue.

## Layout

Each pack zips to a flat tree under the system's foyer folder name:

```
nes.zip
├── nes/
│   ├── Super Mario Bros (USA, Europe).cht
│   ├── ...
```

The foyer browser's installer extracts the zip into `/foyer/cheats/`
preserving the directory layout, so the player picks up
`/foyer/cheats/<system>/<rom-stem>.cht` automatically.

## Tracking upstream

CI is triggered by:

- **Push of any `v*.*.*` tag on this repo** (manual cut-over with a
  pinned upstream tag).
- **Scheduled weekly run** (Sunday 06:00 UTC) — pulls the latest
  upstream release and re-cuts.
- **`workflow_dispatch`** for ad-hoc rebuilds.

The published `manifest.json` records which upstream `libretro-database`
tag each pack was sliced from, so foyer can show a "based on X" hint
in Settings.

## Coverage

System folders match foyer's `system_db.cpp`. Every system that has
upstream cheats gets a pack:

- `nes`, `snes`, `gb`, `gbc`, `gba`, `n64`, `nds`
- `genesis`, `megadrive`, `mastersystem`, `gamegear`, `saturn`, `dc`, `32x`, `segacd`
- `psx`, `psp`
- `atari2600`, `atari7800`, `atarilynx`

Packs without upstream cheats (`gc`, `ngp`, `ngpc`) are skipped — the
empty zip would be confusing.

## License

Cheat content is MIT-licensed by libretro contributors (see the
upstream COPYING file). foyer-cheats's repackaging — slicing,
renaming, manifest assembly — is also released under MIT.
