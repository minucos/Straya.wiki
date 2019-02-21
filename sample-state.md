```JS
{
  entities: {
    users: {
      1: {
         id: 1,
         email: "paulhogan@dundee.com.au"
         password_digest: 
         session_token: 
      },
      2: {
         id: 2,
         email: "tobias.dundridge@900dollarydoos.com.au"
         password_digest: 
         session_token: 
      },
      3: {
         id: 3,
         email: "andy@thegoodword.gov.au"
         password_digest: 
         session_token: 
      }
    },
    routes: {
      1: {
         id: 1,
         title: "A Booting"
         description: "Don't worry, its just a little kick in the run"
         location: "Canberra, ACT, Australia"
         creator_id: 3
      },
      2: {
         id: 2,
         title: "Neighbours"
         description: "Going next door ain't easy in Oz"
         location: "Alice Springs, NT, Australia"
         creator_id: 2
      },
      3: {
         id: 3,
         title: "Funnel Web Sprint"
         description: "Don't forget to check your shoes before taking on this route"
         location: "Sydney, NSW, Australia"
         creator_id: 1
      },
    },
    workouts: {
      1: {
         id: 1,
         title: "It was an emergency!"
         body: "The neighbours confirmed theirs is also draining clockwise"
         type: "cycle"
         distance: 60
         start_time: 12:00
         end_time: 19:00
         user_id: 1
         route_id: 2
      },
      2: {
         id: 2,
         title: "Our proudest tradition" 
         body: "Bring out the boot!"
         type: "run"
         distance: 4
         start_time: 15:30
         end_time: 16:00
         user_id: 3
         route_id: 1
      },
      3: {
         id: 3,
         title: "Thats not a knife..."
         body: "THIS is a knife!"
         type: "run"
         distance: 10
         start_time: 23:00
         end_time: 00:00
         user_id: 1
         route_id: 3
      }
    },
    comments: {
      1: {
         id: 1,
         body: "This workout cost us 900 dollarydoos"
         author_id: 4
         route_id: 2
         workout_id: 1
      },
      2: {
         id: 2,
         body: "Hey! Mr Prime Minister! I've got a complaint.... ANDY!!!"
         author_id: 5
         route_id: 1
         workout_id: 2
      },
      3: {
         id: 3,
         body: "I see you've played knifey-spoony before"
         author_id: 6
         route_id: 3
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