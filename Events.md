The "Events" [module](/JohnBarton27/Azzenda/wiki/Modules) in [Azzenda](/JohnBarton27/Azzenda) is built for scheduling events for an organization.

## Event Objects
The "Event" object contains the following fields:

Name | Type | Description
---|---|---
`name` | _String_ | The name of the event
`project` | _Project_ | The project associated with the event
`startDateTime` | _DateTime_ | The start date/time of the event
`endDateTime` | _DateTime_ | The end date/time of the event
`location` | _String_ | The location of the event
`type` | _String_ | The type of event ("_Training Session_", "_Film Shoot_", etc.)
`guestsAttending` | _Array of Users_ | List of all users who have accepted invitations
`guestsPending` | _Array of Users_ | List of all users who have not responded

*Note that "Event Requests" are different than "Events" and use different objects/fields.

## Scheduling Events
Azzenda schedules events based on the known and interpreted availability of potential guests. When creating an event, the event "host" can specify both "required" guests and "additional" guests.

_See [Creating an Event](/JohnBarton27/Azzenda/wiki/Creating-an-Event) for more details_

### Required Guests
**Required** guests are specific individuals that are required to be at the event. Their attendance is a top priority for the scheduler. These guests are the first to be notified of a potential event date, and their responses (either accepting or rejecting the event invite) determine whether or not the event will be scheduled at a certain time.

### Additional Guests
**Additional** guests are chosen from "pools" of users. After all the **Required** guests have "agreed" upon a date/time for the event (if applicable), then an initial set of potential **Additional** guests are sent invites. Unlike the **Required** guests, if an **Additional** guest rejects an invite, that guest will not attend the event and another potential **Additional** guest is pulled from the same "pool" of users. 

These "pools" come from the [Groups](/JohnBarton27/Azzenda/wiki/Groups) module, and are meant to "fill a role" on the day of the event. From a video production standpoint, for example, a "pool" of users could be all users who are Actors, or all users who are Audio Producers.

## Event Notifications
Users are notified in a number of different situations. These notifications go to the internal site's [Messages](/JohnBarton27/Azzenda/wiki/Messages) [module](/JohnBarton27/Azzenda/wiki/Modules), as well as each notified users' "Preferred Method of Contact".

### Event Invites
Anytime a user is "invited" to an event, they are notified and prompted to reply by either "Accepting" or "Rejecting" the event invite. As stated above, for some events, if the user is a **Required** user, submitting a "Rejection" response will force the event to be re-scheduled. For **Additional** users, "Rejecting" an invite will cause the scheduler to search for another **Additional** user to replace them.

### Host Notifications
The "Host" (or "Hosts") of the event will receive notifications when any of the following happens:

* A **Required** guest either accepts or rejects the invitation
* A new date/time is proposed for the event (after a **Required** guest rejects an invite)
* Any "pool" requirement of **Additional** guests is satisfied (i.e., requested 3 Actors and 3 Actors have accepted)
* Any "pool" requirement of **Additional** guests cannot be satisfied (i.e., requested 2 Camera Operators, but less than 2 Camera Operators accept - in this situation, the Host is given the choice to reschedule or force the event to happen anyway)