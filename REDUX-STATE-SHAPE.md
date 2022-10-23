```
store = {
  session: {},
  groups: {
    allGroups: {
      [groupId]: {
        groupData,
      },
    },
    singleGroup: {
      groupData,
      GroupImages: [imagesData],
      Organizer: {
        organizerData,
      },
      Venues: [venuesData],
    },
    members; [
    Members: {memberData}
    ],
  },
  events: {
    allEvents: {
      [eventId]: {
        eventData,
        Group: {
          groupData,
        },
        Venue: {
          venueData,
        },
      },
    },
    singleEvent: {
      eventData,
      Group: {
        groupData,
      },
      Venue: {
        venueData,
      },
      EventImages: [imagesData],
      Members: [membersData],
      Attendees: [attendeeData],
    },
  },
};
```