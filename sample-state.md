```JS
{
  entities: {
    users: {
      1: {
         id: 1,
         email: "paulhogan@dundee.com.au"
      },
      2: {
         id: 2,
         email: "tobias.dundridge@900dollarydoos.com.au"
      },
      3: {
         id: 3,
         email: "andy@thegoodword.gov.au"
      }
    },
    routes: {
      1: {
         id: 1,
         title: "A Booting"
         description: "Don't worry, its just a little kick in the run"
         location: "Canberra, ACT, Australia"
         creatorId: 3
      },
      2: {
         id: 2,
         title: "Neighbours"
         description: "Going next door ain't easy in Oz"
         location: "Alice Springs, NT, Australia"
         creatorId: 2
      },
      3: {
         id: 3,
         title: "Funnel Web Sprint"
         description: "Don't forget to check your shoes before taking on this route"
         location: "Sydney, NSW, Australia"
         creatorId: 1
      },
    },
    workouts: {
      1: {
         id: 1,
         title: "It was an emergency!"
         body: "The neighbours confirmed theirs is also draining clockwise"
         type: "cycle"
         distance: 60
         startTime: 12:00
         endTime: 19:00
         userId: 1
         routeId: 2
      },
      2: {
         id: 2,
         title: "Our proudest tradition" 
         body: "Bring out the boot!"
         type: "run"
         distance: 4
         startTime: 15:30
         endTime: 16:00
         userId: 3
         routeId: 1
      },
      3: {
         id: 3,
         title: "Thats not a knife..."
         body: "THIS is a knife!"
         type: "run"
         distance: 10
         startTime: 23:00
         endTime: 00:00
         userId: 1
         routeId: 3
      }
    },
    comments: {
      1: {
         id: 1,
         body: "This workout cost us 900 dollarydoos"
         authorId: 4
         routeId: 2
         workoutId: 1
      },
      2: {
         id: 2,
         body: "Hey! Mr Prime Minister! I've got a complaint.... ANDY!!!"
         authorId: 5
         routeId: 1
         workoutId: 2
      },
      3: {
         id: 3,
         body: "I see you've played knifey-spoony before"
         authorId: 6
         routeId: 3
         workoutId: 3
      }
    },
    cheers: {
      1: {
         id: 1,
         authorId: 1
         routeId: 2
         workoutId: 3
      },
      2: {
         id: 1,
         authorId: 3
         routeId: 3
         workoutId: 2
      },
      3: {
         id: 1,
         authorId: 2
         routeId: 1
         workoutId: 1
      }
    },
    friends: {
      1: {
         id: 1,
         userId: 1
         friendId: 2 
      },
      2: {
         id: 1,
         userId: 3
         friendId: 1 
      },
      3: {
         id: 1,
         userId: 2
         friendId: 1 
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