```js
store = {
    session: {
        user: {
            id,
            firstName,
            lastName,
            email
        },
    },
    groups: {
        groupId: {
            groupData,
            Organizer: {
                userData of the owner of the group
            },
            Images: [
                array of images uploaded to a group
            ]
        }
    },
    events: {
        eventId: {
            eventData, 
            Group: {
                groupData for the group hosting the event
            },
            Venue: {
                venueData for the venue location
            }
        }
    },
}
```