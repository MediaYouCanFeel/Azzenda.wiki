This page describes the process of Creating an Event in [Azzenda](/JohnBarton27/Azzenda) using the [Events](/JohnBarton27/Azzenda/wiki/Events) [module](/JohnBarton27/Azzenda/wiki/Modules).

Events can be created from the main "Events" page. Events can only be created by administrators and project owners. 

## Step 1: Basic Information
Basic information will be filled out on the left half of the first page of the "Create Event" overlay. This information includes:

Name | Default | Description
---|---|---
Host | Creator | A drop-down box allowing the creator to search for and select a host. Multiple hosts can be added.
Project | N/A | A drop-down box allowing the creator to search for and select an associated Project. Only one Project can be associated with an Event.
Type | N/A | A drop-down box allowing the creator to search for and select the type of event. Each Event may only be of one type.
Description | N/A | A paragraph-length text-box that allows the creator to describe the event in detail.

The right half of the first page allows the creator to choose details about the date and time of the event. To begin, the creator must pick either **Fixed** or **Range** date/time. 

A **Fixed** date/time event is an event that will be scheduled for a specific date and time. A **Fixed** date/time event does not take into account the availability of the users invited. This is commonly used for doing something like filming a live event. 

A **Range** date/time event will be scheduled within a certain range of dates and times (supplied by the creator). The final scheduling of a **Range** date/time event will be based on the availability of users invited. This is commonly used for setting up meetings or internal film shoots, etc.

Wireframes are shown below:
<br>
<img src="https://cloud.githubusercontent.com/assets/4752520/7913745/5684085c-0840-11e5-8b09-106dd469d0d4.png" alt="Info - Fixed Date" width="500"/>
<br>
<img src="https://cloud.githubusercontent.com/assets/4752520/7913747/56c98f44-0840-11e5-9691-fdbc865f809f.png" alt="Info - Range Date" width="500"/>

## Step 2: Selecting Guests
Azzenda's Events module can invite guests in two different ways - by selecting specific **Required** guests, or by selecting certain "groupings" of possible **Additional** guests. Event creators can use one or both methods of selecting guests when creating an event.

### Required Guest Selection
**Required** guests are selected one-by-one by the creator. These are members whose presence is crucial to the event. Without them, the event cannot be run. From a film perspective, **Required** guests would include a lead actor/actress, the director, etc. **Required** guests' availability is the highest priority for scheduling a **Range** date/time event.

### Additional Guest Selection
**Additional** guests can be thought of as "filling in" the rest of the event. The event creator will select a [Group](/JohnBarton27/Azzenda/wiki/Groups) to pick people from, and then specify the number of people required from that group. Once again, from our film example, the event creator could request "3 Audio Producers", "4 Production Assistants", "1 Camera Operator", etc.

Wireframes are shown below:

<br>
<img src="https://cloud.githubusercontent.com/assets/4752520/7913746/56c8d2b6-0840-11e5-9e54-958a7e8aebd9.png" alt="Invitations" width="500"/>
<br>
<img src="https://cloud.githubusercontent.com/assets/4752520/7913748/56d7863a-0840-11e5-9cdd-e3a821c9e117.png" alt="Review" width="500"/>

## Event Requests and Events
Event Requests are different from Events. Upon the completion of the "Create an Event" form, an Event Request is created, not an Event. One Event Request is created for each user invited. These Event Requests are what trigger notifications to be sent to each invited member, and contain information like "proposed start date", "proposed start time", "user's PMC", etc.