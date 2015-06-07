[Azzenda](/JohnBarton27/Azzenda/)'s Event Objects are managed through the [Event](/JohnBarton27/Azzenda/wiki/Events) [module](/JohnBarton27/Azzenda/wiki/Modules).

The "Event" object contains the following fields:

Name | Type | Required | Description
---|---|---|---
`name` | _String_ | Yes | The name of the event
`description` | _String_ | Yes | Details about the event
`project` | _Project_ | No | The project associated with the event
`fixedDate` | _Boolean_ | Yes | Tells if fixed (true) or range (false)
`scheduledDateTimeRange` | _Object_ | No | The currently scheduled Date/Time range
`''.startDateTime` | _Date_ | No | The scheduled start date/time of the event
`''.endDateTime` | _Date_ | No | The scheduled end date/time of the event
`''.length` | _String_ | No | The formatted length of the event ("3 days, 4 hours, and 5 minutes")
`requestedDateTimeRange` | _Object_ | Yes | The requested Date/Time ranges
`''.DateTimes` | _Array_ | Yes | An array of date/time ranges used for scheduling, in order of preference
`''.''.start` | _Date_ | Yes | The requested start date/time of the event (may either correspond to a fixed date or a range)
`''.''.end` | _Date_ | Yes | The requested end date/time of the event (may either correspond to a fixed date or a range)
`''.''.parameters` | _StringArray_ | Yes | An array of parameters defining how the requested dates will be used in the scheduling process. First string should be either 'date','time', or 'dateTime', second string should be either 'fixed','range', or 'exception'
`''.length` | _Number_ | No | The length in milliseconds of the event
`location` | _String_ | Yes | The location of the event
`type` | _String_ | Yes | The type of event ("_Training Session_", "_Film Shoot_", etc.)
`''.users` | _ObjectArray_ | No | users who have been invited and their statuses, etc.
`''.users` | _UserRef_ | No | invited user ref
`''.status` | _String_ | No | user's status ('Attending', 'Pending', 'Declined')
`''.parameters` | _StringArray_ | No | user scheduling parameters, such as 'required'
`''scheduleParameters` | _StringArray_ | No | Other scheduling parameters, probably for things like prioritizing new members or something like that

