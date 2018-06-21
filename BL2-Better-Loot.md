# Download / Detailed Info

[BL2 Better Loot](https://github.com/BLCM/BLCMods/tree/master/Borderlands%202%20mods/Apocalyptech/BL2%20Better%20Loot%20Mod) |
----|

**Current Version:** v1.2.2

# Description

This mod aims to make loot in Borderlands 2 "better" in general. It's essentially a cheat mod, intended for those BL2 players like myself who tend to play in Normal most of the time, dislike grinding, get bored easily by the uninteresting and drab loot that typically gets dropped in-game, and who often end up just resorting to Gibbed to be able to play around with some better gear. The goal, personally, was to get the loot drops in-game to a point where I never felt tempted to open up Gibbed.

See the link above for a very thorough README containing all the details of what exactly the mod does. 

# Changelog

**v1.2.2**, April 25, 2018:
 * Changed mod filenames to have a `.txt` extension.

**v1.2.1**, April 25, 2018:
 * Fixed an error in the Torgue Token quantity improvement section.
 * Fixed a conflict between our "Force Alignment COMs Blue And Higher" section and
   our "Exhaustive Weapon/Item Part Unlocks" section.

**v1.2.0**, March 16, 2018 (commit `f5cb4c8cb8db8ad86ce24c69e2bdf2f0af98448e`):
 * Fixed an issue where *Plan B* and *Bright Lights, Flying City* wouldn't reward
   Weapon Slot SDUs on Playthrough 1.
 * Buffed "weighted" pools used by some enemies for drops, to be in line with the rest
   of the mod's drop weights (Marauders being the most obvious example).
 * Changes in the "Reasonable Drops" variant:
   * Nerfed chances of bosses dropping unique gear
   * Nerfed relic drops a bit
 * Set Grenades and Rocket Ammo to be available in the early game, both from vendors
   and world drops
 * Buffed Knuckledragger's drops: will drop from the badass pool, and his custom
   pistol drops will use our improved weights rather than the vanilla game weights.
 * Buffed the early-game shotgun chest (on leaving Windshear Waste) to use our
   custom weights rather than the vanilla game weights.
 * Enforced our blue-rarity lockers a little more thoroughly -- previously it was
   just SMGs/Pistols forced to blue, and other item types (shields, grenades) pulled
   from our main pools.
 * Dumpsters, Bandit Coolers, and Cardboard Boxes will only ever spawn common weapons,
   when they spawn weapons (previously they used the vanilla game's probabilities for
   rarity)
 * Refactor a lot of probability variables *(shouldn't actually have an effect on the
   mod, though it was a pretty big internal change)*

**v1.1.1**, March 7, 2018 (commit `ac9af0507b5b28f51e00f15e047cb019b1fc93e9`):
 * Fixed unlocking early-game elements for Maliwan Aquamarine Snipers on Windows

**v1.1.0**, March 1, 2018 (commit `fc80506d9615f662faec63eadf3fdf0fae5e9d37`):
 * Added "Reasonable Drops" Variant, suffixed original with "Lootsplosion"
 * Added some more folder structure inside many of the Raid Boss improvements,
   so they can be toggled at a more granular level.
 * Fixed an error which was causing Dexiduous's drops to be way too huge, even
   for this mod.
 * Nerfed Witch Doctor Relic drop chance a bit (from 60% -> 40%)
 * Added an optional folder which doubles the standard enemy drop rate (disabled
   by default)
 * Converted some hotfixes which didn't actually need to be hotfixes, to regular
   `set` commands
 * Fixed the "Shields" loot configuration on Digistruct Peak Dahl chests

**v1.0.0**, February 26, 2018 (commit `45e70cdc7982ac22715955e5ffb9e3f5963601c7`):
 * Initial public release
