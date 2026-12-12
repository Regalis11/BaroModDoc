# SelectiveColliderComponent


## Attributes

| Attribute                                | Type         | Default value | Description                                                                                                    |
|------------------------------------------|--------------|---------------|----------------------------------------------------------------------------------------------------------------|
| SpeciesAllowedToPass                     | Identifier[] | ""            | Allows the specified species to pass through this collider.                                                    |
| ItemTagsAllowedToPass                    | Identifier[] | ""            | Allows items with the specified tags to pass through this collider.                                            |
| AllowPassingIfSelectedByAnotherCharacter | bool         | false         | Allows characters to pass through the collider if they are selected by another character (e.g. grabbing a pet) |
| DisableColliderIfBroken                  | bool         | false         | Disables the selective collider if the item is broken.                                                         |
| DisableColliderIfNotAttached             | bool         | true          | Disables the selective collider if the item is not attached to a wall through a holdable component.            |
| BlockClosestWayPoint                     | bool         | false         | If set to true, blocks the closest waypoint to this item.                                                      |
| ClosestWayPointDistance                  | float        | 300           | The maximum squared distance of a waypoint to be considered close enough for BlockClosestWayPoint.             |

This component also supports the attributes defined in: [ItemComponent](ItemComponent.md)

