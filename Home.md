Welcome to the aA-project-Meetup-clone wiki!

## Database Schema
![178128757-09d66881-906b-4a07-8db5-c96b3603c5dc](https://user-images.githubusercontent.com/75222415/180506267-a589b8d2-8d37-4a64-b484-b9f92fad9542.png)

## Pseudocode of Redux State Shape
```store = {
    session: {},
    events: {
        eventId: {
            eventData,
            groupId: "groupType string",
            venue: {
                venueData
            }
        optionalOrderedList: []
        },
    attendees: {
        attendeeId: {
            attendeeData,
            user: {userData},
            event: {eventData}
        },
        optionalOrderedList: []
        },
    groups: {
        normalizedGroupData,
        users: {normalizedUserData},
        events: {normalizedEventData},
        optionalOrderedList: []
        }
    members: {
        memberId: {
            memberData,
            user: {userData},
            group: {groupData}
        },
        optionalOrderedList: []
        },
}
```

## Features List
* Groups
* Members
* Events
* Attendees
* Images