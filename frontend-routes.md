# Frontend Routes
Components are organized as follows:

+ `Root`
  + `App`
    + `NavBar`
    + (component)
    + `Footer`

The below routes - defined in `App` - will render components between `Navbar` and `Footer`

+ `/`
  + `Splash`
+ `/login`
  + `SessionForm`
+ `/signup`
  + `SessionForm`
+ `/search`
  + `SearchComponent`
+ `/dashboard`
  + `FeedIndex`
    + `FeedIndexItem`
+ `/athletes/:athleteId`
  + `AthleteComponent`
  + `FriendIndexComponent`
    + `FriendIndexItem`
+ `/workouts`
  + `WorkoutIndex`
    + `WorkoutIndexItem`
+ `/workouts/:workoutId`
  + `WorkoutShow`
+ `/workouts/new`
  + WorkoutForm
+ `/routes`
  + `RouteIndex`
    + `RouteIndexItem`
+ `/routes/:routeId`
  + `RouteShow`
+ `/routes/new`
  + `RouteForm`