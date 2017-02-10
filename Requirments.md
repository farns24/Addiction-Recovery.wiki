#Introduction

The Addiction Recovery App is targeted for people trying to recover from an addiction as well as their support group. It helps in addiction recovery by 1) Offering a quick way to contact an acountability buddy at the click of a button and 2) by producing reports of when and where triggers occur. 

##Terms
* Accountability Buddy- A Supportive Friend acting who helps by holding the recovering user accountable for daily progress.
* ARA - Addiction Recovery Application. A shorthand for this system
* Recovering user - The main user of the App. One with an addiction that the user is actively trying to quit. 
* RBS - Recovery Backend Server - The back end server that handles all API Requests
* RMA - Recovery Mobile Application - Android (Available in 1.1) 
* RW - Recovery Wearable - For Smart watches (Available in 1.1)

#Functional Requirements

## ARA
* Must send a help message to a friend in 10 seconds or less
* Charts Generated must include times and locations of all incidents

### RBS
* Must be able to send Emails
* Must be able to trigger events at a given time each week

###RMA
* Must have an screen for logging in.
* Must have a widget for triggering events
* When Event is triggered, User is presented with (Under Control) or (Need Help)
* When Help is needed, User is presented with (Call Friend) (Take A walk) (Distractify)

### RW 
* Must have a widget for triggering events.

## 1.1.0 Requirements

### RMA
* Add screen to show stats so far for week.
