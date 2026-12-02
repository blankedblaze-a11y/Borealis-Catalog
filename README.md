<p align="center"><img src="icon.png" width="96" alt="Borealis icon"></p>

# Borealis Catalog

The patches and plugins that [Borealis](https://github.com/blankedblaze-a11y/Borealis) installs on AuroraOS. Borealis reads `catalog.json` from here.

## Patches

Fixed builds of AuroraOS, made from the official `AURORAOS.BIN` of one release. Each is a small `.bps` patch in this repo's Releases, checked by SHA-256 before and after patching.

| Patch | For | What it fixes |
|---|---|---|
| Network + camera fixes | Beta 8 v0.1.7-everest | Big network sends work (Lighthouse needs this); New 2DS XL camera the right way up and brighter indoors |

## Plugins

Aurora Menu plugins (`.bin` files for `SD:/Aurora/amenu/`). None yet.

## Source

AuroraOS is GPL-3.0. The changes these patches make are in `aurora_patch.py`: run `py aurora_patch.py <AuroraOS folder> status` to see them, or `apply <patch>` to make the same build yourself.

## Using these without Borealis

Any BPS patcher (Flips, or a browser ROM patcher) can apply a `.bps` from Releases to the official `AURORAOS.BIN` of the release named above. Plugins can be copied straight into `SD:/Aurora/amenu/`.
