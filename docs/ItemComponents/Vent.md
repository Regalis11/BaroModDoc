# Vent


## Attributes

| Attribute                            | Type   | Default value | Description                                                                                                                                                                                                     |
|--------------------------------------|--------|---------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| MaxOxygenFlowToOtherVents            | float  | 0.0           |                                                                                                                                                                                                                 |
| ShouldOxygenFlowToHull               | bool   | true          | Should oxygen from the vent increase the oxygen level of the hull it is in?                                                                                                                                     |
| FixedOxygenConsumptionFromOtherVents | float  | 0.0           | Makes the vent pull a fixed amount of oxygen from linked vents, regardless of this vent's hull oxygen level.                                                                                                    |
| LinkWithOtherVentsIdOrTag            | string | ""            | Automatically links any vents that have the specified tag or id when this item spawns. Note that any previous links are cleared, meaning that manually placed links done through the submarine editor are lost. |

This component also supports the attributes defined in: [ItemComponent](ItemComponent.md)


## Example
```xml
<Item identifier="intakevent" tags="intakevent" width="143" height="143" category="Machine" linkable="true" allowedlinks="vent,oxygentankrefiller" scale="0.5">
  <Vent MaxOxygenFlowToOtherVents="10000" LinkWithOtherVentsIdOrTag="vent,oxygentankrefiller">
    <Upgrade gameversion="1.15.19.0" LinkWithOtherVentsIdOrTag="vent,oxygentankrefiller" />
  </Vent>
  [...]
</Item>
```

