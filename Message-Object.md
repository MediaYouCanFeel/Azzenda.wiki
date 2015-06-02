[Azzenda](/MediaYouCanFeel/Azzenda/)'s Message Objects are managed through the [Messages](/MediaYouCanFeel/Azzenda/wiki/Messages) [module](/MediaYouCanFeel/Azzenda/wiki/Modules).

The "Message" object contains the following fields:

Name | Type | Required | Description
---|---|---|---
`sender` | _User_ | Yes | The user who wrote/sent the message
`receiver` | _User_ | Yes | The user who receives the message
`receiver.pmc` | _String_ | Yes | The preferred method of contact for the user ("Email", "Text", etc.)
`receiver.phoneNumber` | _String_ | No | The user's phone number
`receiver.phoneProvider` | _String_ | No | The user's phone provider
`receiver.email` | _String_ | No | The user's email address