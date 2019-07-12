POSSIBLE MODEL:

![](https://github.com/SFDO-Sprint-2019-Detroit/EventManagement/blob/master/Documentation/Images/sfNativeWhiteboard.jpg?)

This is a suggested place to start for simple event management. This is not an exhaustive event planning tool and is intended to be customized to meet the needs of each organization

**Campaign**
Represents the Event itself
* Record Type
     * We recommend the use of a new record type called "Event" to differentiate from other kinds of Campaigns
     * When creating a new Event Campaign, you should select the Event Participant Campaign Member record type. See below.
* Page Layout
     * We recommend a custom Event page layout to support additional fields specific to events
* Standard Fields
     * Campaign Name - Internal name of event
     * Start Date - Event Start Date
     * End Date - Event End Date
     * Description - Public facing title (if using Event Management unmanaged package)
     * Budgeted Cost in Campaign - Budget for event 
     * Num Contact in Campaign - number of campaign members related to the event 
     * Expected Revenue - financial goal for the event
* Custom Fields
     * Venue - lookup to Account
     * Venue Address - formula field - Venue__r.BillingAddress
     * Venue Information - large text field
     * Venue Contact - lookup to Contact
     * Contact Email - formula field - Venue_Contact__r.phone
     * Contact Phone - formula field - Venue_Contact__r.email
     * Event Start Time - time field
     * Event End Time - time field
     * Max Attendees - number field
     * "Yes/No On Website" - checkbox - need actual name of this field
     * Expected Attendees - attendee goal for the event.

**Campaign Members**
Represents the people participating in this event.
* Record Type
     * We recommend the use of a new record type called "Event Participant" to differentiate from other kinds of Campaign Members
* Page Layout
     * We recommend a custom Event Participant page layout to support additional fields specific to event participants
* Standard Fields
     * Status - picklist - invited, registered (responded), attended (responded), no-show (responded), cancelled (responded)
     * Contact - attendee 
* Custom Fields
     * Participant Type - picklist - attendee, volunteer, speaker, vendor, sponsor
     * Media Release - checkbox
     * Event Payment - lookup to Opportunity
     * Registrant - formula field - shows Primary Contact from Opportunity so we can easily tell if someone else registered this individual - Event_Payment__r.npsp__Primary_Contact__c
     * Number of Guests - number field - track additional attendees who are unnamed.

**Accounts**
Accounts are used to represent organizations that are related to the event such as Vendors, Venues, and Sponsors. No additional configuration is required.
* Vendors 
* Venues
* Sponsors
* Households - if using NPSP

**Opportunity**
Represents Payments related to the event such as registrations and sponsorship
* Record Type
     * We recommend the use of two new record types to differentiate from other kinds of Opportunities
          * Registration
          * Sponsorship
* Page Layout
     * We recommend a custom Registration and Sponsorship page layouts to support additional fields specific to these record types.
* Standard Fields
     * Opportunity Name - name of opportunity
     * Account - purchaser of ticket or sponsorship
          * May also include Primary Contact if using NPSP
     * Amount - cost of ticket or sponsorship
     * Close Date - date of payment
     * Stage - suggestions only. Customize as you see fit in Setup --> Sales --> Sales Processes
          * Registration - Received (or whatever closed won stage you commonly use)
          * Sponsorship - Prospecting, Qualified, Soliciting, Received, Closed Lost (or the Major Gift Sales Process if you are using NPSP)
     * Primary Campaign Source - lookup to Event Campaign
* Custom Fields - Registration
     * Benefit Value - value of goods and services received for purchase of ticket
     * Tax Deductible Amount - Amount minus Benefit Value. Amount that donor can claim tax deduction for. 
* Custom Fields - Sponsorship
     * See Wiki page Sponsorship Deliverables for suggestions on how to manage these.

**Vendors**
Represents organizations that are providing goods or services (usually paid) for the event such as catering, decorations, entertainment, etc.
* Custom Object
     * Event Vendor
          * Allow Reports
          * Allow Activities
          * Record Name - Autonumber (EVN-{000})
          * Allow Search
* Record Types
     * No additional record types are required.
* Page Layouts
     * One basic page layout is recommended, we suggest the following related lists
          * Files
          * Notes
          * Activities
* Custom Fields
     * Vendor - lookup to Account
     * Event - lookup to Campaign
     * Vendor Contact - lookup to Contact
     * Type - picklist field - types of service vendor might be providing - catering, decor, entertainment, printing, marketing
     * Vendor Details - long text field
     * Amount Due - currency field
     * Paid - checkbox

**List Emails**
* Can be used to track recruitment, list emails + email templates (invitations)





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
