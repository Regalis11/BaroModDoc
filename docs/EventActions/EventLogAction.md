# EventLogAction

Adds an entry to the "event log" displayed in the mission tab of the tab menu. Can also be used to remove
all the entries associated with a given EventIdentifier \(see the Remove property\).

## Attributes

| Attribute       | Type       | Default value | Description                                                                                                                                                                                                                                                                      |
|-----------------|------------|---------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| EventIdentifier | Identifier | ""            | Identifier used to group this log entry with others in the event log, and to determine which icon/name is shown for the group. If empty, defaults to the identifier of the event this action is placed in. Also determines which entries get removed when Remove is set to true. |
| Id              | Identifier | ""            | Identifier of the entry. If there's already an entry with the same id, it gets overwritten. Can contain the same variables as the text (e.g. [location2]), which can be used to keep the entries of different instances of the same mission separate.                            |
| Text            | string     | ""            | Text to add to the event log. Can be the text as-is, or a tag referring to a line in a text file.                                                                                                                                                                                |
| TargetTag       | Identifier | ""            | Tag of the character(s) who should see the entry. If empty, the entry is shown to everyone.                                                                                                                                                                                      |
| SendMessage     | bool       | false         | Should a message popup appear with the text of this log entry?                                                                                                                                                                                                                   |
| Persistent      | bool       | false         | If enabled, this log entry is saved persistently: it's stored in the campaign save file and remains visible in the event log for the rest of the campaign, instead of getting cleared when the round ends.                                                                       |
| Remove          | bool       | false         | If set to true, all the log entries associated with EventIdentifier are removed instead of adding a new entry. Useful for getting rid of outdated persistent entries, e.g. when a quest chain progresses past the point where they're relevant.                                  |



