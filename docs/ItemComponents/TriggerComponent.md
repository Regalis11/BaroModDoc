# TriggerComponent


## Attributes

| Attribute                         | Type    | Default value          | Description                                                                                                                                                                                      |
|-----------------------------------|---------|------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Force                             | float   | 0                      | The maximum amount of force applied to the triggering entitites.                                                                                                                                 |
| DirectionalForce                  | Vector2 | "0,0"                  | The maximum amount of directional force applied to the triggering entitites.                                                                                                                     |
| RelativeDirectionalForce          | bool    | false                  | If true, DirectionalForce is relative to the angle between the target and the item, Similar to Force.<br/>If false, it always pushes in the same direction, with respect to the item's rotation. |
| VerticalForce                     | bool    | true                   | If false, no vertical force will be applied.                                                                                                                                                     |
| HorizontalForce                   | bool    | true                   | If false, no horizontal force will be applied.                                                                                                                                                   |
| DistanceBasedForce                | bool    | false                  | Determines if the force gets higher the closer the triggerer is to the center of the trigger.                                                                                                    |
| ForceFluctuation                  | bool    | false                  | Determines if the force fluctuates over time or if it stays constant.                                                                                                                            |
| MaxVelocity                       | float   | MaxPhysicsBodyVelocity | Maximum velocity the forces can accelerate the target to.                                                                                                                                        |
| ForceFluctuationStrength          | float   | 1                      | How much the fluctuation affects the force. 1 is the maximum fluctuation, 0 is no fluctuation.                                                                                                   |
| ForceFluctuationFrequency         | float   | 1                      | How fast (cycles per second) the force fluctuates.                                                                                                                                               |
| ForceFluctuationInterval          | float   | 0.01                   | How often (in seconds) the force fluctuation is calculated.                                                                                                                                      |
| Radius                            | float   | 0                      |                                                                                                                                                                                                  |
| Width                             | float   | 0                      |                                                                                                                                                                                                  |
| Height                            | float   | 0                      |                                                                                                                                                                                                  |
| BodyOffset                        | Vector2 | "0,0"                  |                                                                                                                                                                                                  |
| ApplyEffectsToCharactersInsideSub | bool    | false                  |                                                                                                                                                                                                  |
| MoveOutsideSub                    | bool    | false                  |                                                                                                                                                                                                  |

This component also supports the attributes defined in: [ItemComponent](ItemComponent.md)


## Example
```xml
<Item identifier="pipeweakpoint1_water" nameidentifier="pipeweakpoint" category="Misc" tags="weakpoint,pipeweakpoint" linkable="true" allowedlinks="valve" scale="0.5" damagedbyexplosions="true" receivesubmarineimpacts="true" impacttolerance="6.5" impactdamage="2" impactdamageprobability="0.2">
  <TriggerComponent updatewhenbroken="true" triggeredby="Character,Item" relativedirectionalforce="true" verticalforce="false" directionalforce="-180,0" distancebasedforce="true">
    <IsActiveConditional targetitemcomponent="Pump" currflow="gt 0" />
    <Conditional IsPlayer="false" />
    <Attack onlyhumans="true">
      <Affliction identifier="slow" strength="30" />
    </Attack>
    <TriggerComponent updatewhenbroken="true" triggeredby="Character" radius="75" relativedirectionalforce="true" ForceFluctuation="true" ForceFluctuationStrength="0.75" ForceFluctuationInterval="1.0" directionalforce="-200,0" />
  </TriggerComponent>
  <TriggerComponent updatewhenbroken="true" triggeredby="Character" relativedirectionalforce="true" verticalforce="false" directionalforce="-250,0" distancebasedforce="true">
    <IsActiveConditional targetitemcomponent="Pump" currflow="gt 0" />
    <Conditional IsPlayer="true" />
    <Attack onlyhumans="true">
      <Affliction identifier="slow" strength="30" />
    </Attack>
    <TriggerComponent updatewhenbroken="true" triggeredby="Character" radius="75" relativedirectionalforce="true" ForceFluctuation="true" ForceFluctuationStrength="0.2" ForceFluctuationInterval="1.0" directionalforce="-450,0" />
  </TriggerComponent>
  [...]
</Item>
```

