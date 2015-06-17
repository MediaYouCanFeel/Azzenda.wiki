The following are test cases for [Azzenda](/MediaYouCanFeel/Azzenda/)'s [Events](/MediaYouCanFeel/Azzenda/wiki/Events) [module](/MediaYouCanFeel/Azzenda/wiki/Modules).

Things to be tested:
* Creating an Event with varying parameters:
 * Fixed Date/Range Date
 * 1 Required Guest
 * 2 or more Required Guests
 * 1 Additional Guest from 1 Pool
 * 2 or more Additional Guests from 1 Pool
 * 1 Additional Guest from 1 Pool, 1 Additional Guest from a separate pool
 * 2 or more Additional Guests from 1 Pool, 2 or more Additional Guests from a separate pool
 * All combinations of the "Required" and "Additional" Guests
* Responding to an Event:
 * Accepting as a Required Guest
 * Rejecting as a Required Guest

# Protractor Tests
These tests will use Protractor, a front-end testing tool that can run entire scenarios. These tests assume the [Initial Protractor Tests](/MediaYouCanFeel/Azzenda/wiki/Initial-Protractor-Tests) have been run.

***

### Creating an Event (Fixed Date, 2 Required Users)

_Prerequisites_: [Initial Protractor Tests](/MediaYouCanFeel/Azzenda/wiki/Initial-Protractor-Tests)

We want to create an Event with a Fixed Date and 2 Required Users, meaning that we already know the date and time we want the event to take place and there will be two specific people required to attend. After ensuring we are logged in as Gustavo Fring, we create this Event with the following parameters:

Field | Value 
---|---
`name` | Time to Cook
`type` | Cooking Session
`location` | Laundromat
`project` | Gus Fring's Meth Empire
`description` | We'll be cooking up a big batch of that crystal blue persuasion.
`startDate` | January 3rd, 2016
`startTime` | 3:00 PM
`host` | Gustavo Fring
`requiredGuests` | Walter White, Jesse Pinkman

This should send invitations to Walter White, Jesse Pinkman, and Gustavo Fring.

***

### Creating an Event (Fixed Date, Additional Users from One Group)

_Prerequisites_: [Initial Protractor Tests](/MediaYouCanFeel/Azzenda/wiki/Initial-Protractor-Tests)

We want to create an Event with a Fixed Date and Additional Users, meaning that we already know the date and time we want the event to take place and we will be selecting guests from a pool. After ensuring we are logged in as Walter White, we create this Event with the following parameters:

Field | Value 
---|---
`name` | Heisenberg's Annual Cook-a-thon
`type` | Cooking Session
`location` | RV
`project` | Operation Crystal Blue
`description` | It's that time of year again - get ready to get together and cook up some more crystal.
`startDate` | November 15th, 2015
`startTime` | 10:00 AM
`host` | Walter White
`additionalGuests` | 1 Meth Cook

This should send invitations to Walter White and either Jesse Pinkman or Todd Alquist.

***

### Creating an Event (Fixed Date, Required & Additional Guests from One Group)

_Prerequisites_: [Initial Protractor Tests](/MediaYouCanFeel/Azzenda/wiki/Initial-Protractor-Tests)

We want to create an Event with a Fixed Date and Additional Guests, meaning that we have an exact date and time in mind for the Event, have one specific person who must be there, and must have other guests (who could be anyone). After logging in as Skyler White, create an Event with the following information:

Field | Value 
---|---
`name` | Walt's Birthday Bash
`type` | Party
`location` | 308 Negra Arroyo Lane, Albuquerque, New Mexico 
`project` | Save Walter White
`description` | We'll be celebrating Walt's birthday with a pool party!
`startDate` | September 7th, 2015
`startTime` | 5:00 PM
`host` | Skyler White
`requiredGuests` | Walter White
`additionalGuests` | 2 White Family Members

This should send invitations to Walter White, Skyler White, and 2 of the 3 remaining White Family Members (Walter White Jr., Hank Schrader, and Marie Schrader).

***

### Responding to an Invite ("Time to Cook")

_Prerequisites_: [Initial Protractor Tests](/MediaYouCanFeel/Azzenda/wiki/Initial-Protractor-Tests), [Creating an Event (Fixed Date, 2 Required Users)](/MediaYouCanFeel/Azzenda/wiki/Event-Test-Scenarios#creating-an-event-fixed-date-2-required-users)

We want to respond to the invitations for the "Time to Cook" Event. Both Walter White and Jesse Pinkman were invited by the host, Gustavo Fring.

**Respond as Walter White (Yes)**: After logging in as Walter White, accept the invitation to "Time to Cook". Walter White should now appear as "Attending" on the Individual Events page for the Event. Gustavo Fring should have received an email noting that Walter White accepted the invitation.

**Respond as Jesse Pinkman (No)**: After logging in as Jesse Pinkman, decline the invitation to "Time to Cook". Jesse Pinkman should now appear as "Not Attending" on the Individual Events page for the Event. Gustavo Fring should have received an email noting that Jesse Pinkman, a Required Guest, declined the invitation and provide options of either continuing the Event (as planned) without him, or trying to reschedule for a different time.