# Backend Routes

## HTML 
+ `GET` `/` `StaticPagesController`

## API Endpoints
### **`athletes`**
+ `GET` `/api/athletes/:id` returns a single athlete for the profile page
+ `POST` `/api/athletes/` signs up a new user

### **`session`**
+ `POST` `/api/session/` logs in a user
+ `DELETE` `/api/session/` logs out a user

### **`workouts`**
+ `GET` `/api/workouts/` returns all workouts for workout index page
+ `GET` `/api/workouts/:id` returns a single workout for workout show page
+ `POST` `/api/workouts/` creates a new workout
+ `PATCH` `/api/workouts/:id` edits a workout
+ `DELETE` `/api/workouts/:id` removes a workout

### **`routes`**
+ `GET` `/api/routes/` returns all workouts for route index page
+ `GET` `/api/routes/:id` returns single workout for show page
+ `POST` `/api/routes/` creates a new route
+ `PATCH` `/api/routes/:id` edits a route
+ `DELETE` `/api/routes/:id` removes a route

### **`comments`**
+ `POST` `/api/workouts/workout_id/comments` comment on to a workout
+ `DELETE` `/api/workouts/workout_id/comments` remove your comment from a workout

### **`cheers`**
+ `POST` `/api/workouts/workout_id/cheers` cheer on to a workout
+ `DELETE` `/api/workouts/workout_id/cheers` remove your cheer from a workout