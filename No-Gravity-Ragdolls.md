# Screenshot
![Floating](http://i.imgur.com/WUIHpNq.jpg)

# Download
[No-Gravity Ragdolls](https://github.com/BLCM/BLCMods/blob/master/Borderlands%202%20mods/Aaron0000/NoGravityRagdolls.txt)|
----|

## Description
Makes most freshly-made ragdolls and such float weightlessly. Some have not been altered since that could potentially cause issues.

Be sure to merge this with your main Patch file, since it uses hotfixes and such.

## Adjusting Ragdoll Lifespan and how long they flop around
If you want to change how long the ragdolls last or flop around, look for these lines inside the WillowGame.ini file, located at C:\Users\ (Username)\Documents\My Games\borderlands 2\willowgame\Config ;

SecondsBeforeConsideringRagdollRemoval=600.0     
(How long in seconds ragdolls last in seconds.)

SecondsBeforeVisibleRagdollRemoval=600.0     
(How long in seconds ragdolls in seconds until you can't see them)

SecondsBetweenRagdollRemovalAttempts=1.0     
(How long in seconds goes between each attempt of the game to remove a ragdoll once the lifespan is up.)

SecondsBeforePhysicsShutsDown=8.0     
(How long in seconds ragdolls can flop around and not freeze in place.)