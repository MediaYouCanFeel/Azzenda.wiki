[Azzenda](/JohnBarton27/Azzenda/)'s Event Objects are managed through the [Event](/JohnBarton27/Azzenda/wiki/Events) [module](/JohnBarton27/Azzenda/wiki/Modules).

The "Event" object contains the following fields:

Name | Type | Description
---|---|---
`name` | _String_ | The name of the event
`description` | _String_ | Details about the event
`project` | _Project_ | The project associated with the event
`startDateTime` | _DateTime_ | The start date/time of the event
`endDateTime` | _DateTime_ | The end date/time of the event
`location` | _String_ | The location of the event
`type` | _String_ | The type of event ("_Training Session_", "_Film Shoot_", etc.)
`guestsAttending` | _Array of Users_ | List of all users who have accepted invitations
`guestsPending` | _Array of Users_ | List of all users who have not responded

