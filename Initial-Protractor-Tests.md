The following are the initial tests to run for [Azzenda](/MediaYouCanFeel/Azzenda/) before any other tests are run. These Protractor tests will put some usable data into the database. Ensure the database is empty before starting for best results.

## Creating Users
**Initial User**
Create an initial user by "Signing Up" with the following information:

_Walter White_

Field | Value 
---|---
`firstName` | Walter
`lastName` | White
`phone1` | 505
`phone2` | 555
`phone3` | 1258
`phoneProvider` | Sprint
`emailAddress` | thecook@heisenberg.com
`pmc` | email
`admin` | true

**Other Users**
Create a few other users (via the "Create User" menu, not "Sign Up").

_Jesse Pinkman_

Field | Value 
---|---
`firstName` | Jesse
`lastName` | Pinkman
`phone1` | 505
`phone2` | 148
`phone3` | 3369
`phoneProvider` | AT&T
`emailAddress` | capncook@heisenberg.com
`pmc` | email
`admin` | false


_Saul Goodman_

Field | Value 
---|---
`firstName` | Saul
`lastName` | Goodman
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
`phone1` | 505
`phone2` | 555
`phone3` | 5544
`phoneProvider` | Verizon
`emailAddress` | manager@lospollos.com
`pmc` | email
`admin` | false


_Marie Schrader_

Field | Value 
---|---
`firstName` | Marie
`lastName` | Shrader
`phone1` | 505
`phone2` | 555
`phone3` | 2245
`phoneProvider` | Verizon
`emailAddress` | purple@ilovepurple.com
`pmc` | email
`admin` | false


_Skyler White_

Field | Value 
---|---
`firstName` | Skyler
`lastName` | White
`phone1` | 505
`phone2` | 555
`phone3` | 4321
`phoneProvider` | AT&T
`emailAddress` | swhite@beneke.com
`pmc` | email
`admin` | false

This gives us a total of 6 users in the system.