# Download / Detailed Info

[TPS Better Loot](https://github.com/BLCM/BLCMods/tree/master/Pre%20Sequel%20Mods/Apocalyptech/TPS%20Better%20Loot%20Mod) |
----|

**Current Version:** v1.1.0

# Description

This mod aims to make loot in The Pre-Sequel "better" in general. It's essentially a cheat mod, intended for those TPS players like myself who tend to play in Normal most of the time, dislike grinding, get bored easily by the uninteresting and drab loot that typically gets dropped in-game, and who often end up just resorting to Gibbed to be able to play around with some better gear. The goal, personally, was to get the loot drops in-game to a point where I never felt tempted to open up Gibbed.

See the link above for a very thorough README containing all the details of what exactly the mod does.

# Changelog

**v1.1.0**, July 27, 2018 (commit `11073b0bfb839721a3a23cc6baff40b4ebf337ee`):
 * Converted to BLCM format *(BLCMM is now required; FilterTool is not supported)*
 * Merged all versions into a single master file
   * "Lootsplosion" and "Reasonable" variants are options in a mutually-exclusive
     category in the mod, rather than separate files
   * Removed "standalone" and "standalone offline" variants *(this is now much better
     managed by BLCMM)*
 * Added three extra drop quality presets, for a total of five:
   * Excellent (formerly "Lootsplosion")
   * Very Good
   * Good (formerly "Reasonable")
   * Improved
   * Stock-ish
 * Added wider selection of boss unique drop rate selections
 * Added a category to choose drop quantities for bosses, in addition to the drop rates
 * Allow customized legendary pool by providing options for adding uniques, rather
   rather than hardcoding them all at once.  Moved that category up to being a
   top-level category as well.
 * Force some early-game gear unlocks to always happen
 * Fixed Swagman drop quantity
 * Fixed a UCP 2.1 error which prevents Flame Knuckle from equipping a weapon or
   shield in Playthrough 1.
 * Removed disabled-by-default categories which I'd had in there for my own testing
   purposes.  No real need to have them in there in the first place, and it just made
   checking/unchecking the mod fraught with potential unintended side effects.
 * Added a byline in the header comments
 * Alphabetized a few categories which needed it, and some general reorganization

**v1.0.3**, April 25, 2018 (commit `2618668b068b93a397820dcbabcae9bf83a67fd8`):
 * Renamed mod files to have a `.txt` extension.

**v1.0.2**, April 12, 2018 (commit `ab6d3690552f622078e1863fa66f584ab678cd29`):
 * Fixed Iwajira / Volcantis / Odjurymir's drop pool so that the Hail isn't vastly
   preferred over the other drops.

**v1.0.1**, April 3, 2018 (commit `94e1898dfe792f7be67e5a25d55055499ae4709f`):
 * Tweak to how we set up the legendary Class Mod pools, for compatibilty with my
   TPS No Wasted COMs mod (specifically to use the same method used in the BL2
   Better Loot Mod).  No actual effect on how the mod behaves.

**v1.0.0**, March 30, 2018 (commit `616fd5f420637a7ef28107ca440377d83c435025`):
 * Initial public release
