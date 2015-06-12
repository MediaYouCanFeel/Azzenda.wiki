[Azzenda](/JohnBarton27/Azzenda/)'s Project Objects are managed through the [Project](/JohnBarton27/Azzenda/wiki/Projects) [module](/JohnBarton27/Azzenda/wiki/Modules).

The "Project" object contains the following fields:

Name | Type | Description
---|---|---
`name` | _String_ | The name of the project
`type` | _String_ | The type of project ("Web Series", "Music Video", etc.)
`eventsUpcoming` | _Array of Events_ | List of future [Events](/JohnBarton27/Azzenda/wiki/Events) attached to the Project
`eventsPast` | _Array of Events_ | List of past Events attached to the project
`usersAttached` | _Array of Users_ | List of [Users](/JohnBarton27/Azzenda/wiki/User-Objects) attached to the Project
`owner` | _User_ | User who "owns" the project
`specialUsers` | _Hashmap [User, String]_ | Users who have special roles in the Project ("Director", "Writer", "Lead Actress", etc.)
`isArchived` | _boolean_ | True if project has been "archived", false if still  "active"