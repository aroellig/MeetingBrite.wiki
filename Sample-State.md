{
  entities: {
    Events: {
      1: {
        id: 1,
        description: "French Club meeting",
        Creator_id: 1,
      },
      2: {
        id: 2,
        description: "Singles Brunch",
        Creator_id: 2,
      },
      3: {
        id: 3,
        Description: "Tango Class",
        Creator_id: 13,
      }
    },
    users: {
      1: {
        id: 1,
        username: "Big_Guy",       
      },
      2: {
        id: 2,
        username: "Cool_Dude",

      }
    },
    Reviews: {
        1: {
           id: 1, 
           User_id: 2,
           Event_id: 1
        }
    }
  },

  session: { currentUserId: 25 }
}