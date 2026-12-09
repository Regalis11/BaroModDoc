# ModifyLocationAction

Modifies the current location in some way \(e.g. adjusting the faction, type of name\).

## Attributes

| Attribute             | Type       | Default value | Description                                                                                                                                                           |
|-----------------------|------------|---------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| TargetLocation        | Target     | Default       |                                                                                                                                                                       |
| Faction               | Identifier | ""            | Identifier of the faction to set as the location's primary faction (optional).                                                                                        |
| SecondaryFaction      | Identifier | ""            | Identifier of the faction to set as the location's secondary faction (optional).                                                                                      |
| ResetKilledCharacters | bool       | false         | Resets the list of previously killed characters in the location, which means the population can be set to a specific value without it being reduced by recent deaths. |
| Type                  | Identifier | ""            | Identifier of the location type to set as the location's new type (optional)                                                                                          |
| TargetLocationType    | Identifier | ""            | Identifier of the location with the specific type that should be changed, only relevant when the TargetLocation is set to LocationType.                               |
| Name                  | Identifier | ""            | New name to give to the location (optional). Can either be the name as-is, or a tag referring to a line in a text file.                                               |
| ClearMissions         | bool       | false         | If true, all the currently available missions are cleared from the location.                                                                                          |



