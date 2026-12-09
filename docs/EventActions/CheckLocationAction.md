# CheckLocationAction

Check whether the reputation of the crew for a specific faction meets some criteria \(e.g. equal to, larger than or less than some value\).

## Attributes

| Attribute               | Type       | Default value | Description                                                                                                       |
|-------------------------|------------|---------------|-------------------------------------------------------------------------------------------------------------------|
| TargetLocation          | Target     | Default       |                                                                                                                   |
| RequiredFaction         | Identifier | ""            | If set, the faction of the current location needs to match this value.                                            |
| RequiredLocationType    | Identifier | ""            | If set, the type of the location needs to match this value.                                                       |
| MinPopulationPercentage | float      | -1.0          | If set, the population of the current location needs to be above this value for the check to succeed.             |
| MaxPopulationPercentage | float      | 1             | If set, the population of the current location needs to be below or equal to this value for the check to succeed. |



