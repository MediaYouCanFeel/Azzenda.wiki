The following are the initial tests to run for [Azzenda](/MediaYouCanFeel/Azzenda/) before any other tests are run. These Protractor tests will put some usable data into the database. Ensure the database is empty before starting for best results.

## Creating Users
**Initial User**
Create an initial user by "Signing Up" with the following information:

_Walter White_

Field | Value 
---|---
`firstName` | Walter
`lastName` | White
`suffix` | N/A
`phone1` | 505
`phone2` | 555
`phone3` | 1258
`phoneProvider` | Sprint
`emailAddress` | thecook@heisenberg.com
`pmc` | email
`admin` | true

**Other Users**
Create a few other users (via the "Create User" menu, not "Sign Up").


_Skyler White_

Field | Value 
---|---
`firstName` | Skyler
`lastName` | White
`suffix` | N/A
`phone1` | 505
`phone2` | 555
`phone3` | 4321
`phoneProvider` | AT&T
`emailAddress` | swhite@beneke.com
`pmc` | email
`admin` | false


_Jesse Pinkman_

Field | Value 
---|---
`firstName` | Jesse
`lastName` | Pinkman
`suffix` | N/A
`phone1` | 505
`phone2` | 148
`phone3` | 3369
`phoneProvider` | AT&T
`emailAddress` | capncook@heisenberg.com
`pmc` | email
`admin` | false


_Hank Schrader_

Field | Value 
---|---
`firstName` | Hank
`lastName` | Schrader
`suffix` | N/A
`phone1` | 505
`phone2` | 555
`phone3` | 2257
`phoneProvider` | T-Mobile
`emailAddress` | asacschrader@abqdea.com
`pmc` | email
`admin` | false


_Marie Schrader_

Field | Value 
---|---
`firstName` | Marie
`lastName` | Schrader
`suffix` | N/A
`phone1` | 505
`phone2` | 555
`phone3` | 2245
`phoneProvider` | Verizon
`emailAddress` | purple@ilovepurple.com
`pmc` | email
`admin` | false


_Walter White, Jr._

Field | Value 
---|---
`firstName` | Walter
`lastName` | White
`suffix` | Jr.
`phone1` | 505
`phone2` | 148
`phone3` | 3369
`phoneProvider` | AT&T
`emailAddress` | flynn@savewalterwhite.com
`pmc` | email
`admin` | false


_Saul Goodman_

Field | Value 
---|---
`firstName` | Saul
`lastName` | Goodman
`suffix` | N/A
`phone1` | 505
`phone2` | 555
`phone3` | 4455
`phoneProvider` | T-Mobile
`emailAddress` | jmcgill@hhm.com
`pmc` | email
`admin` | false


_Gustavo Fring_

Field | Value 
---|---
`firstName` | Gustavo
`lastName` | Fring
`suffix` | N/A
`phone1` | 505
`phone2` | 555
`phone3` | 5544
`phoneProvider` | Verizon
`emailAddress` | manager@lospollos.com
`pmc` | email
`admin` | true


_Mike Ehrmantraut_

Field | Value 
---|---
`firstName` | Mike
`lastName` | Ehrmantraut
`suffix` | N/A
`phone1` | 505
`phone2` | 555
`phone3` | 1134
`phoneProvider` | T-Mobile
`emailAddress` | ilovekaylee@imaboss.com
`pmc` | email
`admin` | false


_Lydia Rodarte-Quayle_

Field | Value 
---|---
`firstName` | Lydia
`lastName` | Rodarte-Quayle
`suffix` | N/A
`phone1` | 505
`phone2` | 555
`phone3` | 2234
`phoneProvider` | Sprint
`emailAddress` | lrodar@madrigal.com
`pmc` | email
`admin` | false


_Todd Alquist_

Field | Value 
---|---
`firstName` | Todd
`lastName` | Alquist
`suffix` | N/A
`phone1` | 505
`phone2` | 555
`phone3` | 3343
`phoneProvider` | AT&T
`emailAddress` | todd@vamonospest.com
`pmc` | email
`admin` | false

This gives us a total of 11 users in the system.

## Creating/Assigning Groups
The _All Members_ Group should have been automatically created and all members should have been added to that Group upon creation. The follow Groups should now be created (and the subsequent members added to each Group):

**White Family Members**: Walter White, Skyler White, Walter White Jr., Marie Schrader, Hank Schrader

**Meth Cooks**: Walter White, Jesse Pinkman, Todd Alquist

**Lawyers**: Saul Goodman

**Men**: Walter White, Jesse Pinkman, Saul Goodman, Gustavo Fring, Mike Ehrmantraut, Hank Schrader, Walter White Jr., Todd Alquist

**Women**: Skyler White, Marie Schrader, Lydia Rodarte-Quayle

Including _All Members_, there should now be 6 Groups.

## Creating Projects
Create the following Projects:

* Gus Fring's Meth Empire
* Operation Crystal Blue
* Cure Walt's Cancer

There should now be 3 Projects created.

## Creating Event Types
Create the following Event Types:

* Meeting
* Cooking Session
* Party
* Breakfast

There should now be 4 Event Types.


This should complete the initial set-up for testing.