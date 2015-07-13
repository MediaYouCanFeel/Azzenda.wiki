_Previous Build: [Build 0.6](/MediaYouCanFeel/Azzenda/wiki/Build-0.6) | Next Build: [Build 0.8](/MediaYouCanFeel/Azzenda/wiki/Build-0.8)_

Build 0.7 is an [Azzenda](/MediaYouCanFeel/Azzenda) [Build](/MediaYouCanFeel/Azzenda/wiki/Builds) that was released on July 12, 2015. It included the following features:

# Main Changes
For this build (and future builds), a video demo was produced to showcase some of the major changes:

[Build 0.7 Demo](https://youtu.be/ZkbLGfzz4xk)

A summary of these changes is also provided below.

## Protractor Tests
Protractor tests were written for Signing Up, Creating Users, Signing In, and Creating Groups. All tests currently pass.

## User Authentication
The "username" field on Users was removed. Instead, "email" will be used for logging in to Azzenda. This reduces the amount of information each User will have to remember.

Only one User can "Sign Up" for Azzenda. After this initial User, all other Users must be created by a site admin.

## Creating User Bug Fixes
All redirects now work correctly. After Signing Up or Signing In, the User is now redirected to the Dashboard. After Creating a User, the User is redirected back to the [Roster](/MediaYouCanFeel/Azzenda/wiki/Roster).

## Style Consistency
All Modules now have the correct Azzenda Header. There are still pages without this Header, but that will be fixed in an upcoming Build.

## Additional Guests
The Create Event modal can now select "Additional Guests" ("2 Directors", "3 Actors", etc.). This information is not yet being passed to the backend, but is contained entirely in the frontend for now. This will be fixed in a future Build.

# Next Steps
In the next few builds, we plan to accomplish the following:

* Messages Module
 * Get Azzenda to send and receive text messages and emails
* Finish implementing the "Create Event" workflow
* Roster improvements
 * Make the Roster incredibly useful and easy-to-use.
 * Add more to each User's "Profile" page.