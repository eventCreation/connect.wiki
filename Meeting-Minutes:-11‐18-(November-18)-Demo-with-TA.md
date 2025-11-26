# November 18 2025 meeting minutes with TA Hareeme
- went through demo of app. no major issues, though we are lacking unit tests.
- main priority should be getting all functionality working.
- live demo next week: show off best 4-5 features in 3 minute presentation. you can have a video as a backup if there are tech problems.
- use next lab session (Nov. 25) to test what devices you want to use during live demo.
- add capacity to list
- add search through events by keywords and days available
- try to be feature complete and with unit tests

### Commitments (Nov. 18 - Nov. 25)
- Sam
  - Admin US
    - (complete) 03.05.01, 03.02.01, 03.07.01 : browse + remove profiles
    - (complete) 03.06.01, 03.02.01 : browse + remove images
    - (complete) 03.08.01 : browse notifications
      - can be implemented better
    - (complete) 03.04.01, 03.01.01 : browse + remove events
  - (complete) 01.02.04 : user deletes their profile
  - (complete) update edit event to edit poster
  - (complete) fix delete profile to delete created events 
    - maybe move function to entrant class for 01.02.04
  - (complete) fix viewmodel issue 
    - issue details: admin activity viewmodel use modifies navigation activity viewmodel 

- Amelia
  - implement 01.01.04: event filtering + filter UI
  - added progress bars to the event manager to add a visual for the organizer( Hareeme's suggestion)
  - changed the layout for notifications to add indicators for notification types
  - implmented a switch to the admin layout through a password on the profile page
  - completed US 01.01.03 so that only open events are shown
  - finished US 02.06.05 to display the user names in the csv file
  - lots of general layout fixes and UI optimization

- Sasha
  - debugging database
  - implement 01.01.04: event filtering

- Levent
  -worked on geolocation
  -finished cancel entrant
  - geolocation map

- Cam
  - continued to implement qr scanning(almost finished just encountering bugs)

- Xander
  - fixed MyEvents (lists display and pressing event directs to details)
  - implemented leave waitlist from event details
  - implemented delete entrant from Waiting, Pending, Enrolled, Declined List
  - Implemented refreshing the fragment when joining/leaving the waitlist 
  - implemented refreshing lists in Entrant Manager when organizer deletes and entrant from a list
  - wrote tests for joining and leaving waitlists
  - removing events from user all event list