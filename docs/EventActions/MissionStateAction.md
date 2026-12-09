# MissionStateAction

Changes the state of missions. The way the states are used depends on the type of mission.

## Attributes

| Attribute         | Type          | Default value | Description                                                                                                                           |
|-------------------|---------------|---------------|---------------------------------------------------------------------------------------------------------------------------------------|
| MissionIdentifier | Identifier    | ""            | Identifiers of the missions whose states to change. Leave blank to only set the state of the mission that triggered the parent event. |
| Operation         | OperationType | Set           | The operation to perform on missions' states.                                                                                         |
| State             | int           | 0             | The value to apply to missions' states.                                                                                               |
| ForceFailure      | bool          | false         | If set to true, missions are forced to fail without a chance of retrying them.                                                        |
| ForceRetry        | bool          | false         | If set to true, missions are forced to retry even if they were completed.                                                             |



