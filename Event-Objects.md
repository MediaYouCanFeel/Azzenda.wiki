[Azzenda](/JohnBarton27/Azzenda/)'s Event Objects are managed through the [Event](/JohnBarton27/Azzenda/wiki/Events) [module](/JohnBarton27/Azzenda/wiki/Modules).

The "Event" object contains the following fields:

Name | Type | Description
---|---|---
`name` | _String_ | The name of the event
`description` | _String_ | Details about the event
`project` | _Project_ | The project associated with the event
`scheduledDateTimeRange.startDateTime` | _Date_ | The scheduled start date/time of the event
`scheduledDateTimeRange.endDateTime` | _Date_ | The scheduled end date/time of the event
`scheduledDateTimeRange.length` | _String_ | The formatted length of the event ("3 days, 4 hours, and 5 minutes")
`requestedDateTimeRange.startDateTime` | _Date_ | The requested start date/time of the event (may either correspond to a fixed date or a range)
`requestedDateTimeRange.endDateTime` | _Date_ | The requested end date/time of the event (may either correspond to a fixed date or a range)
`requestedDateTimeRange.length` | _String_ | The formatted length of the requested event ("3 days, 4 hours, and 5 minutes")
`requestedDateTimeRange.parameters` | _StringArray_ | An array of parameters defining how the requested dates will be used in the scheduling process (Currently, array should only have one value, either "fixed", or "range")
`location` | _String_ | The location of the event
`type` | _String_ | The type of event ("_Training Session_", "_Film Shoot_", etc.)
`guests.users` | _Array of Users_ | List of all users who have been invited
`guests.status` | _Array of Users_ | List of each user's status ("Accepted", "Pending", etc.)

