# Helldivers Hotfixer Modpack

A set of HellForge mods for Helldivers 2 that are built to work together. There are two ways to play them: take the full set and bring the weaker arsenal up to the level of the meta-defining options, or keep the game's balance and improve how it handles.

**Version 0.9.8 (beta), with Meta Mender 0.9.8.1.** Site and patch notes: https://telair-jc.github.io/helldivers-hotfixer/

## Choose your experience

### Complete Experience (all six mods)

Choose the Complete Experience for:

- Arsenal rebalanced, weaker weapons and gear improved.
- Lock-on and arc weapons aim for weak points.
- Highest mission difficulties have more frequent patrols and larger encounters.
- Weapon aim is steadier, handling is snappier.
- Secondary weapon progression, more attachment options.
- Clearer stratagem menu with more subcategories.
- Minor particle effect cleanup to reduce aim clutter.
- Intended game balance for the Helldivers Hotfixer modpack.

### Vanilla+ Experience (Arsenal Augmenter, Gunplay Governor, Stratagem Sorter, Particle Pruner)

Choose the Vanilla+ Experience for:

- Minimal changes to the Helldivers 2 game balance.
- Weapon aim is steadier, handling is snappier.
- Secondary weapon progression, more attachment options.
- Clearer stratagem menu with more subcategories.
- Minor particle effect cleanup to reduce aim clutter.

The Complete Experience is Vanilla+ plus Meta Mender and Weakpoint Wrangler, so you can start with Vanilla+ and add those two later.

## The mods

| Group | Mod | Complete | Vanilla+ |
|---|---|---|---|
| Core | [Arsenal Augmenter](https://github.com/Telair-JC/arsenal-augmenter) | ✓ | ✓ |
| Core | [Gunplay Governor](https://github.com/Telair-JC/gunplay-governor) | ✓ | ✓ |
| Quality of life | [Stratagem Sorter](https://github.com/Telair-JC/stratagem-sorter) | ✓ | ✓ |
| Quality of life | [Particle Pruner](https://github.com/Telair-JC/particle-pruner) | ✓ | ✓ |
| Reworked game balance | [Meta Mender](https://github.com/Telair-JC/meta-mender) | ✓ | – |
| Reworked game balance | [Weakpoint Wrangler](https://github.com/Telair-JC/weakpoint-wrangler) | ✓ | – |

Arsenal Augmenter and Gunplay Governor are required together. Meta Mender and Weakpoint Wrangler are required together. Each mod has its own repo with its own README, changelog and releases; download each mod's zip from its Releases page, or [all six in one zip](https://github.com/Telair-JC/helldivers-hotfixer/releases/latest).

## Install

1. Install [HellForge](https://github.com/SkyeShade/HellForge) for Helldivers 2 (a nightly with mod SDK 23 or newer). Keep HELLDIVERS 2 itself installed in Steam and up to date: Particle Pruner takes a few effects from it.
2. Download the pack zip from [this repo's Releases page](https://github.com/Telair-JC/helldivers-hotfixer/releases/latest) and unpack it, but not in HellForge's `mods` folder. It holds the six mod zips.
3. Put the mod zips for your experience straight into `<HellForge>\mods` (keep them as zips), and take out older versions.
4. Switch the mods on on the Mods page and play. After first enabling Arsenal Augmenter, close and restart the game once so the new weapon slots are picked up.

## Playing co-op

All six mods are shared gameplay mods. HellForge compares gameplay mods between the players in a lobby and refuses the join if they differ, so agree on one experience (and one version) first. HellForge's MOD SYNC can offer a joiner the host's copy.

## Patch notes

The patch notes list every number that changed, old → new, grouped by weapon. A badge on each line shows which mod makes it.

- [Complete patch notes](https://telair-jc.github.io/helldivers-hotfixer/complete.html): every change in the Complete Experience, from all six mods.
- [Vanilla+ patch notes](https://telair-jc.github.io/helldivers-hotfixer/vanilla-plus.html): the handling and attachment changes only, from Gunplay Governor and Arsenal Augmenter.

The site is the `docs` folder of this repo (GitHub Pages: branch `main`, folder `/docs`).

## License

MIT, see `LICENSE`. Each mod's README lists its own credits.
