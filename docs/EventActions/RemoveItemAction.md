# RemoveItemAction

Removes \(deletes\) a specific item or items.

## Attributes

| Attribute            | Type       | Default value | Description                                                                                                                                                              |
|----------------------|------------|---------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| TargetTag            | Identifier | ""            | Tag of the item(s) to remove, or characters whose inventory the item(s) should be removed from.                                                                          |
| ItemIdentifiers      | string     | ""            | Optional list of identifiers the item(s) must have. You might for example want to go through all tagged items inside a cabinet, but only remove specific types of items. |
| ItemTags             | string     | ""            | Optional list of tags the item(s) must have.                                                                                                                             |
| Amount               | int        | 1             | Maximum number of items to remove.                                                                                                                                       |
| RemoveContainedItems | bool       | false         | If set, the action removes the items contained inside the target item, instead of the target item itself.                                                                |



