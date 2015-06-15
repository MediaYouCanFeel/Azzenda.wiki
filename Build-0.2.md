_Previous Build: Build 0.1 | Next Build: [Build 0.3](/MediaYouCanFeel/Azzenda/wiki/Build-0.3)_

Build 0.2 is an [Azzenda](/MediaYouCanFeel/Azzenda) [Build](/MediaYouCanFeel/Azzenda/wiki/Builds) released on June 7, 2015.

# Main Changes
## "Splash" Page
A "Splash" page was added:

<img src="https://cloud.githubusercontent.com/assets/4752520/8037173/563f75fe-0dca-11e5-87ce-b2c280400be1.jpg" alt="Splash Page" width="500"/>

This is the only visible page to users who are not logged in. It gives promotional information about each of the modules (activated when a user's cursor hovers over a module) and provides easy-to-find "Sign Up" and "Sign In" buttons.

## "Dash" Page
The current "Dash" page:

<img src="https://cloud.githubusercontent.com/assets/4752520/8037172/5635eed0-0dca-11e5-84ec-eee4c00b16ec.jpg" alt="Dash Page" width="500"/>

All information on the dash page is currently hard-coded. Eventually, this information will be dynamically generated and the module "sections" will be able to be rearranged.

## "Events" Page
The current "Events" page:

<img src="https://cloud.githubusercontent.com/assets/4752520/8037171/5634e8dc-0dca-11e5-93d7-d20016b4a3cb.jpg" alt="Events Page" width="500"/>

Like the "Dash" page, this page is also currently hard-coded. The only functional part is the "Create Events" (+) button, which launches the modal window seen below.

<img src="https://cloud.githubusercontent.com/assets/4752520/8037169/5620a214-0dca-11e5-8531-65b4bc264e50.jpg" alt="Create Event Modal - Fixed Date" width="500"/>

A majority of the front-end development time for this build was spent on this modal window. This window will enable users to create Events by inputting basic information into a few basic forms. On this particular view, the user will define the name of the event, select Project and Type of event from drop-downs (not yet implemented, but will be in [Build 0.3](/MediaYouCanFeel/Azzenda/wiki/Build-0.3)). The datepicker and timepicker are both functional and combine to generate a datetime object, which will be passed to the backend.

<img src="https://cloud.githubusercontent.com/assets/4752520/8037168/5618fcb2-0dca-11e5-835a-fe8f2cb5ce6f.jpg" alt="Create Event Modal - Range Date" width="500"/>

Switching the Date/Time mode from "Fixed" to "Range" via a radio button selection switches the modal to this view. There are now 2 datepickers and 2 timepickers, used to set the "Earliest" and "Latest" date for an event to be scheduled, as well as an "Earliest" and "Latest" time for the event to be scheduled on a date that fits within the given date range (_See [Creating an Event](/MediaYouCanFeel/Azzenda/wiki/Creating-an-Event) for more information on this workflow_).

## Domain
The app is now accessible at [http://azzenda.com:3333](http://azzenda.com:3333).

# Next Steps
The next upcoming features (over the next build or two) will be:
* Adding dropdowns for "Type" and "Project" in the "Create Event" modal
* Create the "Invitations" page for the "Create Event" modal
* Remove hardcoded "Event" sections from the "Dash" and "Events" page and replace them with real data, accessible from the backend