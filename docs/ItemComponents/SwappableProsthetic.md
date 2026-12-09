# SwappableProsthetic


## Attributes

| Attribute      | Type | Default value | Description                                                                                                                                  |
|----------------|------|---------------|----------------------------------------------------------------------------------------------------------------------------------------------|
| ForceMode      | int  | -1            | Can be used to force the prosthetic to stay in a specific mode. -1 = not used.                                                               |
| DrawActiveItem | bool | true          | Should the currently active/equipped item be drawn? May be useful to disable if the equipped item is already visible in the wearable sprite. |

This component also supports the attributes defined in: [ItemComponent](ItemComponent.md)


## Example
```xml
<Item identifier="prostheticbikehornarm" scale="0.55" category="Equipment" tags="smallitem,prosthetic" cargocontaineridentifier="metalcrate" impactsoundtag="impact_metal_light">
  <SwappableProsthetic ForceMode="1" DrawActiveItem="false" />
  <ItemContainer capacity="1" maxstacksize="1" locked="true" drawinventory="false" showcontainedstateindicator="false" removecontaineditemsondeconstruct="true" SpawnWithIdOnce="true" spawnwithid="bikehorn" allowdraganddrop="false" allowswappingcontaineditems="false" />
  [...]
</Item>
```

