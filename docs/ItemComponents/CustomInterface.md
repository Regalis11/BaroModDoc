# CustomInterface


## Attributes

| Attribute                    | Type   | Default value | Description                                                                                                                                                                                                                                             |
|------------------------------|--------|---------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Labels                       | string | ""            | The texts displayed on the buttons/tickboxes, separated by commas.                                                                                                                                                                                      |
| Signals                      | string | ""            | The signals sent when the buttons are pressed or the tickboxes checked, separated by commas.                                                                                                                                                            |
| ElementStates                | string | ""            |                                                                                                                                                                                                                                                         |
| ShowInsufficientPowerWarning | bool   | false         |                                                                                                                                                                                                                                                         |
| IsEnabled                    | bool   | true          |                                                                                                                                                                                                                                                         |
| DisableWhenOperatedByOther   | bool   | false         | Should the interface be disabled for other characters when someone is operating the item (= is the user of a Controller component of the item)? Can be used to prevent others from messing with the interface while e.g. a gunner is using a periscope. |

This component also supports the attributes defined in: [ItemComponent](ItemComponent.md)


## Example
```xml
<Item identifier="surveillancecenter" tags="command" scale="0.5" category="Machine,Electrical" type="Controller" GrabWhenSelected="true" disableitemusagewhenselected="true" damagedbyexplosions="true" explosiondamagemultiplier="0.2" isshootable="true" requireaimtouse="false" requireaimtosecondaryuse="false">
  <CustomInterface canbeselected="true" allowuioverlap="true" ShowInsufficientPowerWarning="true" CloseByClickingOutsideGUIFrame="false">
    <GuiFrame relativesize="0.15,0.18" anchor="CenterLeft" pivot="TopLeft" relativeoffset="0.214,0.001" style="ItemUI" />
    <Button text="label.previouscamera" connection="prev_camera" signal="-1" />
    <Button text="label.nextcamera" connection="next_camera" signal="1" />
  </CustomInterface>
  <ConnectionPanel selectkey="Action" canbeselected="true" msg="ItemMsgRewireScrewdriver" hudpriority="10" allowuioverlap="true">
    <GuiFrame relativesize="0.2,0.32" minsize="400,350" maxsize="480,420" anchor="Center" style="ConnectionPanel" />
    <RequiredSkill identifier="electrical" level="40" />
    <StatusEffect type="OnFailure" target="Character" targetlimbs="LeftHand,RightHand" AllowWhenBroken="true">
      <Sound file="Content/Sounds/Damage/Electrocution1.ogg" range="1000" />
      <Explosion range="100.0" force="1.0" flames="false" shockwave="false" sparks="true" underwaterbubble="false" />
      <Affliction identifier="stun" strength="4" />
      <Affliction identifier="burn" strength="5" />
    </StatusEffect>
    <requireditem items="screwdriver" type="Equipped" />
    <input name="power_in" displayname="connection.powerin" />
    <output name="condition_out" displayname="connection.conditionout" />
    <output name="position_out" displayname="connection.turretaimingout" fallbackdisplayname="inputtype.aim" />
    <output name="trigger_out" displayname="connection.turrettriggerout" fallbackdisplayname="inputtype.shoot" />
    <output name="prev_camera" displayname="connection.prevcamera" signal="-1" />
    <output name="next_camera" displayname="connection.nextcamera" signal="1" />
  </ConnectionPanel>
  <Controller allowingameediting="false" direction="None" RequirePower="true" canbeselected="true" allowuioverlap="true" AllowSelectingWhenSelectedByBot="true" AllowSelectingWhenSelectedByOther="false" msg="ItemMsgInteractSelect" />
  [...]
</Item>
```

