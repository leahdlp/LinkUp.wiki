```javascript
{
  entities: {
    groups: {
      112: {
        id: 112,
        name: "Black Tech Link",
        creatorId: 11,
      },
      42: {
        id: 42,
        name: "Awkward Black Tribe",
        creatorId: 1,
      },
      11: {
        id: 11,
        name: "Black to Yoga",
        creatorId: 99,
      },
      28: {
        id: 28,
        name: "Blerd (BLack nERD) Society of the Bay Area",
        creatorId: 1100,
      }
    },
    events: {
      1: {
        id: 1,
        name: "30 Days of Black Business Day 14: Black Women in Business- A Candid Conversation",
        groupId: 112,
        creatorId: [11],
        date: ,
        time: ,
        location: 
      },
      2: {
        id: 2,
        name: "A Conversation with Actor and Singer Tatiana Ali",
        groupId: 42,
        creatorId: [1],
        date: ,
        time: ,
        location: 
      },
      3: {
        id: 3,
        name: "Online Gentle Yoga - Every Tuesday AND Thursday Morning with Kirsten!!!",
        groupId: 11,
        creatorId: [99],
        date: ,
        time: ,
        location: 
      },
      4: {
        id: 4,
        name: "Happy Hour and Movie Talk: Black Panther",
        groupId: 28,
        creatorId: [1100],
        date: ,
        time: ,
        location: 
      }
    },
    users: {
      11: {
        id: 11,
        name: "Julius de Boer",
        username: "juju",
        createdEventIds: [],
        joinedEventIds: [3, 4],
        joinedGroupIds: [11, 28, 42],      
      },
      25: {
        id: 25,
        name: "Eddie Holiday",
        username: "EdEddNEddy",
        createdEventIds: [],
        joinedEventIds: [1, 2],
        joinedGroupIds: [112],
      }
    },
    calendars: {
      1: {
        id: 1,
        eventId: 2,
        groupId: 42
      },
      2: {
        id: 2,
        eventId: 3,
        groupId: 11
      },
      39: {
        id: 39,
        eventId: 1,
        groupId: 112
      }, 
      62: {
        id: 62,
        eventId: 4,
        groupId: 28
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    signup: [
        "username is taken", 
        "password is not valid", 
        "must have a valid email address"
    ],
    login: ["Incorrect username/password combination"],
    eventForm: [
        "name cannot be blank", 
        "date cannot be blank", 
        "time cannot be blank", 
        "location cannot be blank"
    ],
    groupForm: ["name cannot be blank"]
  },
  session: { currentUserId: 25 }
}
```