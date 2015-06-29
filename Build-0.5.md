_Previous Build: [Build 0.4](/MediaYouCanFeel/Azzenda/wiki/Build-0.4) | Next Build: [Build 0.6](/MediaYouCanFeel/Azzenda/wiki/Build-0.6)_

Build 0.5 is an [Azzenda](/MediaYouCanFeel/Azzenda) [Build](/MediaYouCanFeel/Azzenda/wiki/Builds) that was released on June 28, 2015. It included the following features:

# Main Changes

## Create User
Users can now create Users with this page (/create-user):
![create user page](https://cloud.githubusercontent.com/assets/4752520/8400387/7c53a496-1deb-11e5-959f-fb429fc92833.JPG)

## Profile Pages
Each User now has a unique Profile page, like so (/users/:userId):
![profile page](https://cloud.githubusercontent.com/assets/4752520/8400386/7c51f010-1deb-11e5-816b-0cd7b52241a4.JPG)

Currently, these Profile pages are blank (except for name), but in future builds will contain relevant information about the User, such as Events attended/attending, Groups in, etc.

## Roster Updates
The Roster is now sorted alphabetically (by last name):
![roster](https://cloud.githubusercontent.com/assets/4752520/8400390/7c5673d8-1deb-11e5-919a-ff0df2904d37.JPG)

The Roster, Events, Groups, and Projects all now utilize the "+ New" buttons in the top-right corner.

## Readable Dates
DateTimes are more readable on the "Individual Events" pages:
![readable dates individual events](https://cloud.githubusercontent.com/assets/4752520/8400391/7c570712-1deb-11e5-9091-cd0969419a2a.JPG)

In lists of Events, "relative" dateTimes are used when applicable:
![relative dates list](https://cloud.githubusercontent.com/assets/4752520/8400389/7c5449aa-1deb-11e5-8810-3159bd4443f0.JPG)

On the same day, dates will display as a time ("11:30 PM").
Within a week, dates will display as the day of the week ("Tuesday", "Friday", etc.).
Events greater than a week away will display as MM/DD/YYYY ("09/03/15 at 9:00 AM").

These "relative" dateTimes appear in two places - the main "Events" page and the Dashboard.

## Splash Page
The Splash page no longer contains the "Sign-In" and "Sign-Up" buttons if the User is already logged in:
![splash logged in](https://cloud.githubusercontent.com/assets/4752520/8400388/7c544310-1deb-11e5-820c-3fa1e0d3037c.JPG)

## Protractor Tests
Protractor tests were written to create 3 Users (all via Sign-Up). More tests will be added as more functionality is ready to be tested.

# Next Steps
In the next few builds, we plan to accomplish the following:
 * This build contains a number of bugs related to User sign-in/creation, which will be fixed in a future build.
 * Be able to invite Users to Events
  * Have Users accept or decline Event invitations
 * Be able to add Users to Groups
 * Set-Up Groups pages
 * Set-Up Events pages