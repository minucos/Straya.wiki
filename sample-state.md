```JS
{
  entities: {
    users: {
      1: {
         id: 1,
         email: "tommy@angelgrove.edu"
         password_digest: 
         session_token: 
      },
      2: {
         id: 2,
         email: "kimberley@angelgrove.edu"
         password_digest: 
         session_token: 
      },
      3: {
         id: 3,
         email: "ritaR@moon-dumpster.com"
         password_digest: 
         session_token: 
      }
    },
    routes: {
      1: {
         id: 1,
         title: "Dinozord sprint"
         description: "hot foot it from the Angel Grove high to Zordon's command center"
         location: "Angel Grove, CA"
         creator_id: 1
      },
      2: {
         id: 2,
         title: "Make my fitness grow"
         description: "The distance might be hard, but the putty patrol chasing you is extra motivation to set that PB"
         location: "
         creator_id: 3
      },
      3: {
         id: 3,
         title: "My other rides' a pterodactyl"
         description: "When the zord's in the shop, there's nothing left to do but pedal"
         location: "Angel Grove, CA"
         creator_id: 2
      },
    },
    workouts: {
      1: {
         id: 1,
         title: "Morning run"
         body: ""
         type: "run"
         distance: 10
         start_time: 06:00
         end_time: 07:00
         user_id: 1
         route_id: 1
      },
      2: {
         id: 2,
         title: "Saved the world... AGAIN" 
         body: "Why did it have to happen during gymnastics class?"
         type: "cycle"
         distance: 50
         start_time: 15:30
         end_time: 17:00
         user_id: 2
         route_id: 3
      },
      3: {
         id: 1,
         title: "I hate zordon"
         body: "after 10000 years I'm free... time to get fit"
         type: "run"
         distance: 22
         start_time: 22:00
         end_time: 23:00
         user_id: 3
         route_id: 2
      }
    },
    comments: {
      1: {
         id: 1,
         body: "..."
         author_id: 2
         route_id: 1
         workout_id: 1
      },
      2: {
         id: 1,
         body: "..."
         author_id: 1
         route_id: 1
         workout_id: 1
      },
      3: {
         id: 1,
         body: "..."
         author_id: 2
         route_id: 2
         workout_id: 3
      }
    },
    cheers: {
      1: {
         id: 1,
         author_id: 1
         route_id: 2
         workout_id: 3
      },
      2: {
         id: 1,
         author_id: 3
         route_id: 3
         workout_id: 2
      },
      3: {
         id: 1,
         author_id: 2
         route_id: 1
         workout_id: 1
      }
    },
    friends: {
      1: {
         id: 1,
         user_id: 1
         friend_id: 2 
      },
      2: {
         id: 1,
         user_id: 3
         friend_id: 1 
      },
      3: {
         id: 1,
         user_id: 2
         friend_id: 1 
      }
    }
  },
  ui: {

  },
  errors: {
    login: ["Invalid email or password"],  
  },
  session: { currentUserId: 1 }
}