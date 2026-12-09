# Planter


## Attributes

| Attribute            | Type  | Default value | Description                                                                                                                                                                                                                                                 |
|----------------------|-------|---------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| CurrentWater         | float | 0             | Current water amount in the planter.                                                                                                                                                                                                                        |
| MaxWater             | float | 100           | Maximum water the planter can hold.                                                                                                                                                                                                                         |
| WateringWhenFlooded  | float | 33            | How much water per second seeps into the planter when it's immersed in seawater, in the same units as the planter's water capacity is defined. If this is the same as MaxWater, it takes one second of immersion to completely fill the planter with water. |
| ShowTargetWaterLevel | bool  | false         | When true, the planter's UI panel shows a slider for TargetWaterLevel. Note that it's up to XML to act on that. Defaults to false.                                                                                                                          |
| TargetWaterLevel     | float | 50            | Target water level for the planter, as a percentage of MaxWater (0-100). Note that it's up to XML to act on this, this property only makes sure the value gets stored and synced.                                                                           |
| WaterAboveTarget     | bool  | false         | True while the planter is over its TargetWaterLevel. Can be used in XML to trigger water level regulation.                                                                                                                                                  |
| HasLivingPlant       | bool  | false         | True while the planter contains at least one plant that is not dead. Can be used in XML, e.g. in IsActiveConditionals.                                                                                                                                      |
| SaltAbsorptionRate   | float | 0.025         | How much salt seeps into the planter per second when it's immersed in seawater.                                                                                                                                                                             |
| Salinity             | float | 0             | Salinity percentage in the planter.                                                                                                                                                                                                                         |
| Fertilizer           | float | 0             | How much fertilizer the planter has.                                                                                                                                                                                                                        |
| FertilizerCapacity   | float | 100           | How much fertilizer can the planter hold.                                                                                                                                                                                                                   |

This component also supports the attributes defined in: [Pickable](Pickable.md), [ItemComponent](ItemComponent.md)


## Example
```xml
<Item identifier="largeplanter" category="Misc" Tags="planter,largeplanter,mediumitem,dontsellitems" scale="0.5" isshootable="true" GrabWhenSelected="true">
  <Planter canbeselected="true" canbepicked="true" pickingtime="5.0" msg="ItemMsgPlantSeed">
    <PlantSlot slot="0" offset="0,32" size="2" />
    <SuitableFertilizer items="fertilizer" />
    <SuitableSeed items="seed" />
    <GuiFrame relativesize="0.2,0.455" minsize="450,341" anchor="CenterLeft" relativeoffset="0.05,-0.05" style="ItemUI" />
  </Planter>
  <ItemContainer capacity="1" maxstacksize="1" hideitems="true" drawinventory="false" uilabel="" allowuioverlap="true" showcontainedstateindicator="false">
    <Containable items="seed" />
  </ItemContainer>
  <Powered PowerConsumption="10" IsActive="true" MinVoltage="0.5" />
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
  [...]
</Item>
```

