[Azzenda](/JohnBarton27/Azzenda/)'s User Objects are managed through the [Roster](/JohnBarton27/Azzenda/wiki/Roster) [module](/JohnBarton27/Azzenda/wiki/Modules).

The "User" object contains the following fields:

Name | Type | Description
---|---|---
`firstName` | _String_ | The first name of the user
`lastName` | _String_ | The last name of the user
`phone1` | _String_ | First 3 digits of phone number (area code)
`phone2` | _String_ | Second 3 digits of phone number
`phone3` | _String_ | Last 4 digits of phone number
`phoneProvider` | _String_ | Name of phone provider (AT&T, Sprint, etc.)
`emailAddress` | _String_ | User's preferred email address
`pmc` | _String_ | User's preferred method of contact (text, email, etc.)
`groupsIn` | _Array of Groups_ | List of all [Groups](/JohnBarton27/Azzenda/wiki/Groups) user is in
`eventsAttended` | _Array of Events_ | List of all [Events](/JohnBarton27/Azzenda/wiki/Events) user has attended (past)
`eventsUpcoming` | _Array of Events_ | List of all Events user has accepted invitations for (future)
`projectsIn` | _Array of Projects_ | List of all [Projects](/JohnBarton27/Azzenda/wiki/Projects) user is attached to
`admin` | _Boolean_ | True if user is an admin, else false
