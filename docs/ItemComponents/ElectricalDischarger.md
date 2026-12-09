# ElectricalDischarger


## Attributes

| Attribute                        | Type       | Default value     | Description                                                                                                                                                                                                            |
|----------------------------------|------------|-------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Range                            | float      | 500               | How far the discharge branches can travel from the main lightning arc.                                                                                                                                                 |
| RangeMultiplierInWalls           | float      | 25                | How much further can the discharge be carried when moving across walls.                                                                                                                                                |
| RaycastRange                     | float      | 0                 | How far the main lightning arc travels from the item.                                                                                                                                                                  |
| DischargeDuration                | float      | 0.25              | The duration of an individual discharge (in seconds).                                                                                                                                                                  |
| Reload                           | float      | 0.25              |                                                                                                                                                                                                                        |
| MainArcVariance                  | float      | 0.5               | Controls how chaotic the main lightning arc is. A higher value creates jagged, spreading arcs with more random paths, while a lower value results in straighter, more predictable lines.                               |
| ChildArcVariance                 | float      | 0.25              | Controls how chaotic the child lightning arcs, traveling in air/water, are. A higher value creates jagged, spreading arcs with more random paths, while a lower value results in straighter, more predictable lines.   |
| ChildArcVarianceAcrossStructures | float      | 0.05              | Controls how chaotic the child lightning arcs, traveling via structures, are. A higher value creates jagged, spreading arcs with more random paths, while a lower value results in straighter, more predictable lines. |
| OutdoorsOnly                     | bool       | false             | If set to true, the discharge cannot travel inside the submarine nor shock anyone inside.                                                                                                                              |
| IgnoreUser                       | bool       | false             |                                                                                                                                                                                                                        |
| ElectricityScale                 | Vector2    | "1.0,1.0"         |                                                                                                                                                                                                                        |
| ElectricityScaleRandomMultiplier | Vector2    | "0.5,2.0"         |                                                                                                                                                                                                                        |
| ElectricityColor1                | Color      | "173,216,230,255" | The discharger effects are lerped randomly between two colors. This is the first color.                                                                                                                                |
| ElectricityColor2                | Color      | "255,255,255,255" | The discharger effects are lerped randomly between two colors. This is the second color.                                                                                                                               |
| SparkParticle                    | Identifier | "ElectricShock"   |                                                                                                                                                                                                                        |
| SparkParticleSize                | Vector2    | "0.3,0.3"         |                                                                                                                                                                                                                        |
| SmokeParticle                    | Identifier | "swirlysmoke"     |                                                                                                                                                                                                                        |
| SmokeParticleSize                | Vector2    | "1.0,1.0"         |                                                                                                                                                                                                                        |
| SparkParticleColorMultiplier     | Color      | "255,255,255,255" |                                                                                                                                                                                                                        |
| SparkParticleInterval            | float      | 50                |                                                                                                                                                                                                                        |
| SparkParticleLifetime            | float      | 0                 | Overrides the particle lifetime. By default, uses the lifetime defined for the particle prefab.                                                                                                                        |

This component also supports the attributes defined in: [Powered](Powered.md), [ItemComponent](ItemComponent.md)


## Example
```xml
<Item identifier="dischargecoil" tags="dischargecoil" category="Machine,Weapon" subcategory="subweapons" Scale="0.5">
  <ElectricalDischarger duration="0.25" outdoorsonly="true" powerconsumption="10000">
    <Attack targetimpulse="50">
      <Affliction identifier="stun" strength="8" />
      <Affliction identifier="electricshock" strength="80" />
      <Affliction identifier="burn" strength="10" />
    </Attack>
    <StatusEffect type="OnUse" target="This">
      <sound file="Content/Items/Weapons/WEAPONS_electricalDischarge1.ogg" range="20000" selectionmode="random" />
      <sound file="Content/Items/Weapons/WEAPONS_electricalDischarge2.ogg" range="20000" />
      <ParticleEmitter particle="risingbubbles" anglemin="0" anglemax="360" particleamount="50" velocitymin="50" velocitymax="100" scalemin="1" scalemax="2" />
      <Explosion range="5000.0" camerashake="5" stun="0" force="0.0" flames="false" shockwave="false" sparks="true" underwaterbubble="false" />
    </StatusEffect>
  </ElectricalDischarger>
  <ConnectionPanel selectkey="Action" canbeselected="true" msg="ItemMsgRewireScrewdriver" hudpriority="10">
    <GuiFrame relativesize="0.2,0.32" minsize="400,350" maxsize="480,420" anchor="Center" style="ConnectionPanel" />
    <RequiredItem items="screwdriver" type="Equipped" />
    <input name="power_in" displayname="connection.powerin" />
    <input name="trigger_in" displayname="connection.turrettriggerin" />
  </ConnectionPanel>
  [...]
</Item>
```

