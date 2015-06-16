The following are test cases for [Azzenda](/MediaYouCanFeel/Azzenda/)'s [Events](/MediaYouCanFeel/Azzenda/wiki/Events) [module](/MediaYouCanFeel/Azzenda/wiki/Modules).

# Protractor Tests
These tests will use Protractor, a front-end testing tool that can run entire scenarios. These tests assume the [Initial Protractor Tests](/MediaYouCanFeel/Azzenda/wiki/Initial-Protractor-Tests) have been run.

**Creating an Event (Fixed Date, 2 Required Users)**

We want to create an Event with a Fixed Date and 2 Required Users, meaning that we already know the date and time we want the event to take place and there will be two specific people required to attend. After ensuring we are logged in as Gustavo Fring, We create this Event with the following parameters:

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


**Creating an Event (Fixed Date, Required & Additional Guests)**

We want to create an Event with a Fixed Date and Additional Guests, meaning that we have an exact date and time in mind for the Event, have one specific person who must be there, and must have other guests (who could be anyone). After logging in as S