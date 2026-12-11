# LinkedControllerCharacterComponent


## Attributes

| Attribute                    | Type  | Default value | Description                                                                                                                                                                                                                    |
|------------------------------|-------|---------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| MaxDeconstructTimeMultiplier | float | 0.5           | Lower limit of the deconstruction time reduction caused by the character missing limbs. For example, 0.25 means missing limbs can reduce the time to 25% at most. Doesn't limit the character's own DeconstructTimeMultiplier. |
| RemoveItemIfCharacterNull    | bool  | true          | Should this item be removed if the linked character is null?                                                                                                                                                                   |

This component also supports the attributes defined in: [ItemComponent](ItemComponent.md)

