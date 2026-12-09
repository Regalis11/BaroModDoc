# ForceSayAction

Forces an entity to say a message in chat.

## Attributes

| Attribute            | Type       | Default value | Description                                                                                                  |
|----------------------|------------|---------------|--------------------------------------------------------------------------------------------------------------|
| TargetTag            | Identifier | ""            | Tag of the entity that should say the message.                                                               |
| Message              | string     | ""            | The message that the entity should say. Can be the text as-is, or a tag referring to a line in a text file.  |
| SayInRadio           | bool       | false         | Should the message that the entity says be sent in radio?                                                    |
| RemoveQuotes         | bool       | true          | Should the message be stripped of any quotation mark characters?                                             |
| RemoveSquareBrackets | bool       | true          | Should the chat message be stripped of all text between square brackets (including the brackets themselves)? |



