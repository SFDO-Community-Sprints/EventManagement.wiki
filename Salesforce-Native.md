POSSIBLE MODEL:

![](https://github.com/SFDO-Sprint-2019-Detroit/EventManagement/blob/master/Documentation/Images/sfNativeWhiteboard.jpg?)

This is a suggested place to start for simple event management. This is not an exhaustive event planning tool and is intended to be customized to meet the needs of each organization

**Campaign Event**
* Record Type
We recommend the use of a new record type called "Event" to differentiate from other kinds of Campaigns
* Page Layout
We recommend a custom Event page layout to support additional fields specific to events
* Standard Fields
Event Date - Start Date/End Date
Description - Public facing title (if using Event Management package)
Budgeted Cost in Campaign - Budget for event
Num Contact in Campaign - rollup of Campaign Members - number of people registered
Expected Revenue - financial goal for the event
* Custom Fields
Venue - lookup to Account
Venue Address - formula field - create sample formula
Venue Information - large text field
Venue Contact - lookup to Contact
Contact Email - formula field - create sample formula
Contact Phone - formula field - create sample formula
Event Start Time - time field
Event End Time - time field
Max Attendees - number field
"Yes/No On Website" - checkbox - need actual name of this field
Attendees Remaining - formula field - create sample formula
Expected Attendees - attendee goal for the event.

*Nice to Haves
Tracking codes for shipped packages


**Campaign Members**

*Custom Fields
Ticket Price?

* attendee, volunteer, sponsor, speaker - add a field or record type to differentiate 

* Can be used to track recruitment, list emails + email templates (invitations)

**Opportunity**
* paid attendees, comp'ed attendees and / or sponsorships
* Group registration = campaign attendees related to the same opportunity

**Accounts**
* vendors - separate, this solution is not ideal
* Venue

**Campaign Tasks** 
* Tasks / Coordination as tasks on the campaign, due dates, owners. However we can not template-ize this

**Campaign Chatter**
* Use chatter with topics on Post-event debriefs, creation of best practices

**Campaign Cases**
* Possible for tracking vendors (relationship between the campaign and vendor recording both good and bad).

**Problems with this model**
* Timelines will not be easily templated in this model (explore solutions) - You could use process builder a number of tasks with dates and assignments and status (hard code), or you could create a flow that helps you create / define task list.
* Table seating does not work in this model
* Public calendars will not work in this model (may need communities)
* No registration page
* Attach speakers to sessions
* You cannot use record type to differentiate campaign members as you can have only one Campaign member record type per campaign

Still Need to Solve For:
* Flesh out "simple" event management design (where should we go custom)
* Document regisration options
* Calendar Code (may be donated via another Sprinter and need to be changed slightly)
* Templated Timelines
* Table Seating
* Speakers
* Multi-Session events (assigning speakers, registrants?)
* Auctions
* Agenda - plus possible event App?
* Shipping details & tracking
