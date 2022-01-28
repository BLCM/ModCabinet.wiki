# Salvador Fixes

**Author:** <a href="ZetaDaemon">ZetaDaemon</a>

**Last Updated:** January 28, 2022

**In Categories:** <a href="BL2%20Other%3A%20Bugfixes">Bugfixes</a>, <a href="BL2%20Characters%20and%20Skills%3A%20Salvador%20Changes">Salvador Changes</a>

## Download Methods

<table>
<tr>
<td align="center">
<b><a href="https://raw.githubusercontent.com/BLCM/BLCMods/master/Borderlands%202%20mods/ZetaDaemon/SalvadorFixes.blcm">Download from Github</a></b>
<br/>
<em>(right click and "Save Link As")</em>
</td>
</tr>
</table>

<table>
<tr>
<td align="center">
<b><a href="https://github.com/BLCM/BLCMods/tree/master/Borderlands%202%20mods/ZetaDaemon">View on Github</a></b>
<br/>
<em>(after clicking on a mod, right click on "Raw" or<br/>"Download," and then "Save Link As")</em>
</td>
</tr>
</table>

## README

The big major thing with this mod is that money shot is fixed! Yes thats right it's fixed, but you will need to install [Python Sdk](https://bl-sdk.github.io/) and [Command Extentions](https://bl-sdk.github.io/mods/CommandExtensions/), one thing to note with the moneyshot fix is that it wont play the sound or do the muzzle flash on the last shot as currently I haven't been able to get that working. Moneyshot now correctly checks for the mag size being less than 10 meaning it now also has the proper damage per level, as well as the damage for each hand is only checking the magazine size for the weapon in that hand, no more abusing jakobs shotguns in the offhand by having the grog in the mainhand
Secondly the tiny tina DLC COMs are now fixed so that the passive bonuses will also properly apply to salvadors left hand.

[View whole README on Github](https://github.com/BLCM/BLCMods/tree/master/Borderlands%202%20mods/ZetaDaemon/README.md)

## Description (from inside mod)

    Load_Package GD_Mercenary_Streaming_SF
    clone -x BehaviorProviderDefinition'GD_Shields.Accessory.Accessory8_Juggernaut_Legendary:BehaviorProviderDefinition_0' BehaviorProviderDefinition'GD_Mercenary_Skills.Gun_Lust.MoneyShot:BehaviorProviderDefinition_0'
    clone -x SkillDefinition'GD_Orchid_BossWeapons.Skills.Skill_Evie:BehaviorProviderDefinition_0.Behavior_AttributeEffect_117.SkillDefinition_0' SkillDefinition'GD_Mercenary_Skills.Gun_Lust.MoneyShot_Left'
    clone -x SkillDefinition'GD_Orchid_BossWeapons.Skills.Skill_Evie:BehaviorProviderDefinition_0.Behavior_AttributeEffect_117.SkillDefinition_0' SkillDefinition'GD_Mercenary_Skills.Gun_Lust.MoneyShot_Right'
    clone -x Behavior_ActivateSkill'GD_Shields.Accessory.Accessory8_Juggernaut_Legendary:BehaviorProviderDefinition_0.Behavior_ActivateSkill_107' Behavior_ActivateSkill'GD_Mercenary_Skills.Gun_Lust.MoneyShot:BehaviorProviderDefinition_0.Behavior_ActivateSkill_1'
    clone -x Behavior_ActivateSkill'GD_Shields.Accessory.Accessory8_Juggernaut_Legendary:BehaviorProviderDefinition_0.Behavior_ActivateSkill_107' Behavior_ActivateSkill'GD_Mercenary_Skills.Gun_Lust.MoneyShot:BehaviorProviderDefinition_0.Behavior_ActivateSkill_2'
    clone -x Behavior_DeactivateSkill'GD_Shields.Accessory.Accessory8_Juggernaut_Legendary:BehaviorProviderDefinition_0.Behavior_DeactivateSkill_142' Behavior_DeactivateSkill'GD_Mercenary_Skills.Gun_Lust.MoneyShot:BehaviorProviderDefinition_0.Behavior_DeactivateSkill_1'
    clone -x Behavior_DeactivateSkill'GD_Shields.Accessory.Accessory8_Juggernaut_Legendary:BehaviorProviderDefinition_0.Behavior_DeactivateSkill_142' Behavior_DeactivateSkill'GD_Mercenary_Skills.Gun_Lust.MoneyShot:BehaviorProviderDefinition_0.Behavior_DeactivateSkill_2'
    clone -x AttributeDefinition'D_Attributes.OffHandWeapon.WeaponClipSize_Offhand' AttributeDefinition'D_Attributes.OffHandWeapon.WeaponBulletsRemainingInClip_Offhand'
    clone -x OffHandWeaponAttributeContextResolver'D_Attributes.OffHandWeapon.WeaponClipSize_Offhand:OffHandWeaponAttributeContextResolver_0' OffHandWeaponAttributeContextResolver'D_Attributes.OffHandWeapon.WeaponBulletsRemainingInClip_Offhand:OffHandWeaponAttributeContextResolver_0'
    clone -x ObjectPropertyAttributeValueResolver'D_Attributes.OffHandWeapon.WeaponClipSize_Offhand:ObjectPropertyAttributeValueResolver_600' ObjectPropertyAttributeValueResolver'D_Attributes.OffHandWeapon.WeaponBulletsRemainingInClip_Offhand:ObjectPropertyAttributeValueResolver_600'
    clone -x AttributeExpressionEvaluator'GD_Weap_SMG.A_Weapons.WT_SMG_Bandit:AttributeExpressionEvaluator_20' AttributeExpressionEvaluator'GD_Mercenary_Skills.Gun_Lust.MoneyShot_Left:AttributeExpressionEvaluator_20'
    clone -x AttributeExpressionEvaluator'GD_Weap_SMG.A_Weapons.WT_SMG_Bandit:AttributeExpressionEvaluator_20' AttributeExpressionEvaluator'GD_Mercenary_Skills.Gun_Lust.MoneyShot_Right:AttributeExpressionEvaluator_20'
    clone -x AttributeInitializationDefinition'GD_Mercenary_Skills.Misc.Init_MoneyShot_DamageCalc' AttributeInitializationDefinition'GD_Mercenary_Skills.Misc.Init_MoneyShot_DamageCalc_ByLevel'
    clone -x AttributeInitializationDefinition'GD_Mercenary_Skills.Misc.Init_MoneyShot_DamageCalc' AttributeInitializationDefinition'GD_Mercenary_Skills.Misc.Init_MoneyShot_DamageCalc_ByLevel_Offhand'
    clone -x AttributeInitializationDefinition'GD_Mercenary_Skills.Misc.Init_MoneyShot_DamageCalc' AttributeInitializationDefinition'GD_Mercenary_Skills.Misc.Init_MoneyShot_DamageCalc_Offhand'
    clone -x AttributeInitializationDefinition'GD_Mercenary_Skills.Misc.Init_MoneyShot_DamageCalc_SmallClipGovernor_P1' AttributeInitializationDefinition'GD_Mercenary_Skills.Misc.Init_MoneyShot_DamageCalc_SmallClipGovernor_P1_Offhand'
    clone -x AttributeInitializationDefinition'GD_Mercenary_Skills.Misc.Init_MoneyShot_DamageCalc_SmallClipGovernor_P2' AttributeInitializationDefinition'GD_Mercenary_Skills.Misc.Init_MoneyShot_DamageCalc_SmallClipGovernor_P2_Offhand'
