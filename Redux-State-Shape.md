```
store = {
    session: {
        user: {
            id,
            firstName,
            lastName,
            email
        }
    },
    groups: {
        groupId: {
            about,
            city,
            createdAt,
            id,
            name,
            numMembers,
            organizerId,
            previewImage,
            private,
            state,
            type,
            updatedAt
        }
    },
    usersGroups: {
        memberOf: [
            {
                about,
                city,
                createdAt,
                id,
                name,
                numMembers,
                organizerId,
                previewImage,
                private,
                state,
                type,
                updatedAt
            }
        ],
        organized: [
            {
                about,
                city,
                createdAt,
                id,
                name,
                numMembers,
                organizerId,
                previewImage,
                private,
                state,
                type,
                updatedAt
            }
        ]
    },
    groupDetails: {
            Organizer: {
                id,
                firstName,
                lastName
            },
            about,
            city,
            createdAt,
            id,
            images: [
                {
                    url
                }
            ],
            name,
            numMembers,
            organizerId,
            private,
            state,
            type,
            updatedAt
    },
    groupEvents: {
        eventId: {
            Group: {
                city,
                id,
                name,
                state
            },
            Venue: {
                city,
                id,
                state
            },
            groupId,
            id,
            name,
            numAttending,
            previewImage,
            startDate,
            type,
            venueId
        }
    },
    events: {
        eventId: {
            Group: {
                city,
                id,
                name,
                state
            },
            Venue: {
                city,
                id,
                state
            },
            groupId,
            id,
            name,
            numAttending,
            previewImage,
            startDate,
            type,
            venueId,
        }
    },
    eventDetails: {
        Group: {
            id,
            name,
            private,
            city,
            state
        },
        Venue: {
            address,
            city,
            id,
            lat,
            lng,
            state
        },
        capacity,
        description,
        endDate,
        groupId,
        id,
        images : [
            {
                url
            }
        ],
        name,
        numAttending,
        price,
        startDate,
        type,
        venueId
    }
}
```