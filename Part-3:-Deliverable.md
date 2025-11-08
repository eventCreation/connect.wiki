## Work Breakdown
- Sasha
  - Worked on everything relating to the backend.
       - Created a draft for how the entire backend will look like.
       - Created Entrant (User), Event, Community Centre, Image objects to store.
       - Created DALs (Data Access Layer) objects to abstract firebase from UI people. These are EntrantDAL, EventDAL, CommunityCentreDAL.
  - Debugged and fixed the CreateEventScreen to properly interact with the database.
  - Helped Amelia with creating the Profile update screen.
  - Helped with displaying Community Centers in the community center screen.
  - Helped with displaying events after clicking on a Community Centre.
- Amelia
  - made ui for most of the screens
    - listview item view layouts
    - entrant manager list fragments: fragment_waitlist, fragment_invited_list, fragment_cancelled_list, fragment_enrolled_list
    - event details ui: fragment_event_details
    - ui for searching events by location: fragment_event_display, fragment_location_display
    - entrant's events ui: fragment_my_events
    - ui for organizer creating events: fragment_event_manager
    - profile ui: fragment_profile
  - implemented showing lottery details
  - Helped Sasha and Xander with creating the Profile update screen and profile display.
  - Helped with displaying Community Centers in the community center screen.
  - Helped with displaying events after clicking on a Community Centre.
- Sam
  - mostly worked on the create event screen backend and ui
    - fragment_edit_event and CreateEventFragment class
  - implemented the backend for the event details screen (screen when event is clicked)
    - EventDetailsFragment
  - created UserViewModel and EventViewModel
    - UserViewModel provides access of the current user's data to fragments
    - EventViewModel provides EventDetailsFragment details on the selected event from the listview
- Xander
  - Mainly worked on notifications (backend and ui) 
  - Implemented Alerts page
  - Helped with implementing navigation bar and profile fragment
  - Helped with setting up adapters for lists
- Cam
  - worked on QR code generation for events and implementation with edit event page
- Levent
  - worked on code for assigned issues


## Addressing Feedback
- 01.06.01 was assumed as low risk because there are other ways to gain access to the event details. The function breaking would have a relatively lower effect on user functionality but it could certainly be mid risk.
- When first reading 02.01.01, we thought it was just about the QR code and it had the same reason as above. Upon re-reading we realized it was also the issue that handles event creation but we forgot to edit the risk.
- login/register functionality was updated to be not required at the start
- subissues were added to large User Stories, such as 02.01.01, Event Creation and QR Code generation
- we've been editing US names to paraphrase the issue, instead of just the number(can be seen in the Issues section on Github)
- the primary tool we used to generate our mockups was Figma
- in the Figma page itself, the pages are titled according to the User Stories. While this wasn't visible in the images captured for part 2 deliverables, they are visible to us as we prototype and develop.
- the QR code was removed from the organizer's create event screen. It is now shown in a separate fragment to allow the organizer to take a screenshot, which can then be placed on the event poster

## Code Base
Available for viewing on our Github repo at the following link: https://github.com/CMPUT301F25sleepy/sleepy-connect

## Code Documentation
We've primarily been focussed on development work and have therefore not built much generated documentation. Many comments still exist in the code to aid with development and code understanding.
Current javadocs can be found here in the Github repo: https://github.com/CMPUT301F25sleepy/sleepy-connect/tree/main/app/javadocs

## Test Cases
We've primarily been focussed on development and completing manual tasks. Due to our busy schedules, we've elected to focus on feature creation and short manual testing rather than investing dev time on test automation.
Unit testing folder: https://github.com/CMPUT301F25sleepy/sleepy-connect/tree/main/app/src/test/java/com/example/sleepy_connect/qrcodeUtil
Intent testing folder: https://github.com/CMPUT301F25sleepy/sleepy-connect/tree/main/app/src/androidTest/java/com/example/sleepy_connect

## Object-oriented design
See UML diagram page (Could not fully complete my apologies -Amelia)

## Product Backlog
See Issues tab for current status of issues.

## User Interface Mockups, Storyboards
Have remained mostly unchanged.

## Demonstration
We intend to continue working on integrating our features during Reading Week to present an app that contains our core functionality for November 18.

## Tool Use
You can find our meeting minutes in the Wiki here on Github. Pull requests, issue updates, are all found here under the projects and issues tabs.

## Notes

## References

