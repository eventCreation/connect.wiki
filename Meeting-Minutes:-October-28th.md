# Login screens within the app
TA said to not use a login screen with passwords and a username, this goes against what Prof Hindle wants. Theres 2 ways to handle how the users info is obtained: we could let the user browse the app but as soon as they wish to sign up for an event they are prompted with all the required details. Alternatively we could simply ask for their info at the start of the app and let them sign up without interruption after the info fragment.

# Entrants should be organizers if they wish
TA said that entrants should feasibly make their own events within their community if they wish, hinting its a basic function. Could alleviate this problem by requiring the user to input an organizer code at startup to gain the organizer privileges. Note that organizers should only have access to their own event that they started, they cannot modify other events as this would create a safety concern where any entrant can modify any event. 

# Duplicate users would cause an issue
TA recommended that we use the device ID as a unique identifier for entrants within the app. This way two people can have the exact same info but can be correctly deleted/modified if referenced by their device ID number.

# Avoid login screens and password management
Prof Hindle does not like second apps or login screens that ask for passwords. We should change our login screen to instead ask for a code for their privilege level (Organizer, Admin). If we decide to ask them for all their info at the start, it should also be here. Sorry Sasha..

# 