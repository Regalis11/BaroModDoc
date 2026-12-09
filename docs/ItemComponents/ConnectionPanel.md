# ConnectionPanel


## Attributes

| Attribute | Type | Default value | Description                                         |
|-----------|------|---------------|-----------------------------------------------------|
| Locked    | bool | false         | Locked connection panels cannot be rewired in-game. |

This component also supports the attributes defined in: [ItemComponent](ItemComponent.md)


## Example
```xml
<Item identifier="largeplanter" category="Misc" Tags="planter,largeplanter,mediumitem,dontsellitems" scale="0.5" isshootable="true" GrabWhenSelected="true">
  <ConnectionPanel selectkey="Action" canbeselected="true" msg="ItemMsgRewireScrewdriver" hudpriority="10">
    <GuiFrame relativesize="0.2,0.32" minsize="400,350" maxsize="480,420" anchor="Center" style="ConnectionPanel" />
    <RequiredSkill identifier="electrical" level="55" />
    <StatusEffect type="OnFailure" target="Character" targetlimbs="LeftHand,RightHand" AllowWhenBroken="true">
      <Sound file="Content/Sounds/Damage/Electrocution1.ogg" range="1000" />
      <Explosion range="100.0" force="1.0" flames="false" shockwave="false" sparks="true" underwaterbubble="false" />
      <Affliction identifier="stun" strength="4" probability="0.5" />
      <Affliction identifier="electricshock" strength="60" />
      <Affliction identifier="burn" strength="5" />
      <ParticleEmitter particle="ElectricShock" DistanceMin="10" DistanceMax="25" ParticleAmount="5" ScaleMin="0.1" ScaleMax="0.12" />
    </StatusEffect>
    <RequiredItem items="screwdriver" type="Equipped" />
    <input name="power" displayname="connection.power" />
    <output name="water_%" displayname="connection.waterpercentageout" />
    <output name="fertilizer_%" displayname="connection.fertilizerpercentageout" />
    <output name="salinity" displayname="connection.salinityout" />
    <output name="light" displayname="connection.lightout" />
    <output name="health_%" displayname="connection.planthealthout" />
  </ConnectionPanel>
  <Holdable pickkey="Use" slots="RightHand+LeftHand" msg="ItemMsgDetachWrench" MsgWhenDropped="ItemMsgPickupSelect" PickingTime="5.0" holdpos="0,-80" handle1="-20,20" handle2="20,20" attachable="true" aimable="true" AttachesToFloor="true" AllowAttachInsideDoors="false" DisallowAttachingOverTags="container,planter" AllowInGameSpriteDepthEditing="true">
    <RequiredItem items="wrench,deattachtool" excludeditems="multitool" type="Equipped" />
    <!-- the message and the required items are read from the saved item instead of prefab, so planters saved before the wrench requirement need to be updated -->
    <Upgrade gameversion="1.15.13.0" msg="ItemMsgDetachWrench">
      <RequiredItem items="wrench,deattachtool" excludeditems="multitool" type="Equipped" />
    </Upgrade>
  </Holdable>
  <Powered PowerConsumption="10" IsActive="true" MinVoltage="0.5" />
  [...]
</Item>
```

