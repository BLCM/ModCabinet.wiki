# Vacuum Combustion

**Author:** <a href="Zazk0u">Zazk0u</a>

**Last Updated:** March 13, 2024

**In Categories:** <a href="TPS%20General%20Gameplay%20and%20Balance%3A%20Elements%20and%20Damage%20Types">Elements and Damage Types</a>, <a href="TPS%20Quality%20of%20Life%3A%20General%20QoL">General QoL</a>

## Download Methods

<table>
<tr>
<td align="center">
<b><a href="https://raw.githubusercontent.com/BLCM/BLCMods/master/Pre%20Sequel%20Mods/Zazk0u/QoL/Vacuum%20Combustion/Vacuum%20Combustion.blcm">Link to Mod File</a></b>
<br/>
<em>(right click and "Save Link As")</em>
</td>
</tr>
</table>

<table>
<tr>
<td align="center">
<b><a href="https://github.com/BLCM/BLCMods/tree/master/Pre%20Sequel%20Mods/Zazk0u/QoL/Vacuum%20Combustion">View on Github</a></b>
<br/>
<em>(after clicking on a mod, right click on "Raw" or<br/>"Download," and then "Save Link As")</em>
</td>
</tr>
</table>

## README

This mod change the incendiary status type to slag from ignite to bypass the vacuum restriction, allowing burn status effects.

Burning status effects not applying in vacuum is hard coded in the game engine, it checks if it the dot use the Ignite status effect type somehow.

If you need to use a
* StatusEffectExpressionEvaluator
* OzBehavior_ForceSpreadStatusEffect
* Behavior_StatusEffectSwitch
* Functions with Python using the status effect type as an argument

For an incendiary effect in your mod, it will needs to use STATUS_EFFECT_Amp instead of STATUS_EFFECT_Ignite.

[View whole README on Github](https://github.com/BLCM/BLCMods/tree/master/Pre%20Sequel%20Mods/Zazk0u/QoL/Vacuum%20Combustion/README.md)

## Description (from inside mod)

    BLTPS Vacuum Combustion V1.0
    by Zazk0u
    Licensed under Attribution 4.0 International (CC BY 4.0)
    
    Change the incendiary status type to slag to bypass the vacuum restriction.
    If something is broken, you can contact me in the Shadow's Hideout discord server.


## Changelog

**v1.0** -
* Uploaded
