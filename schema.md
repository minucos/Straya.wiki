# Database Schema

## `users`
| column name | data type | details |
|---|---|---|
| `id` | integer | not null, primary key |
| `email` | string | not null, unique, indexed |
| `location` | string | optional |
| `password_digest` | string | not null |
| `session_token` | string | not null, indexed |

+ Users have many routes workouts, comments, friends, and cheers

## `routes`
| column name | data type | details |
|---|---|---|
| `id` | integer | not null, primary key |
| `title` | string | not null |
| `description` | string | optional |
| `location` | string | not null, indexed |
| `creator_id` | integer | not null, indexed |

* Routes belong to a creator(User)
* Routes have many workouts, cheers, and comments

## `workouts`
| column name | data type | details |
|---|---|---|
| `id` | integer | not null, primary key |
| `title` | string | not null |
| `body` | string | optional |
| `type` | string | not null, indexed |
| `distance` | integer | optional |
| `start_time` | time | not null |
| `end_time` | time, not null |
| `user_id` | integer | not null, indexed |
| `route_id` | integer | not null, indexed |

* Workouts belong to a User and Route
* Workouts have many cheers and comments

## `comments`
| column name | data type | details |
|---|---|---|
| `id` | integer | not null, primary key |
| `author_id` | integer | not null, indexed |
| `workout_id` | integer | not null, indexed |
| `route_id` | integer | not null, indexed |

* Comments is a joins table
* Comments belong to an author(User)
* Comments belong to a Workout or Route (not both)

## `cheers`
| column name | data type | details |
|---|---|---|
| `id` | integer | not null, primary key |
| `author_id` | (integer | not null, indexed |
| `workout_id` | integer | not null, indexed |
| `route_id` |integer | not null, indexed |

* Cheers is a joins table
* Cheers belong to an author(User)
* Cheers belong to a Workout or Route (not both)

## `friends`
| column name | data type | details |
|---|---|---|
| `id` | integer | not null, primary key |
| `user_id` | integer | not null, indexed |
| `friend_id` | integer | not null, indexed |

* Friends is a joins table
* It will link Users can have many Friends(Users) through this table