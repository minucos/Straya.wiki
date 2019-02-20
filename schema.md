# Database Schema

## Users
| column name | data type | details |
|---|---|---|
| username | string | not null, unique, indexed |
| location | string | optional |
| email | string | not null, unique |
| password_digest | string | not null |
| session_token | string | not null, indexed |

Users will have many routes, workouts, comments, friends, and cheers.

## Routes
| column name | data type | details |
|---|---|---|
| title | string | not null |
| description | string | optional |
| location | string | not null, indexed |
| creator_id | integer | not null, indexed |

Routes will belong to a creator(User). They will have many workouts, cheers, and comments.

## Workouts
| column name | data type | details |
|---|---|---|
| title | string | not null |
| body | string | optional |
| type | string | not null, indexed |
| distance | integer | optional |
| start_time | time | not null |
| end_time | time, not null |
| user_id | integer | not null, indexed |
| route_id | integer | not null, indexed |

Workouts will belong to a User and Route. They will also have many cheers and comments.

## Comments
| column name | data type | details |
|---|---|---|
|author_id | integer | not null, indexed |
|workout_id | integer | not null, indexed |
|route_id | integer | not null, indexed |

Comments is a joins table. Each comment will belong to an author(User), and also to a Workout or Route (not both).

## Cheers
| column name | data type | details |
|---|---|---|
| author_id | (integer | not null, indexed |
| workout_id | integer | not null, indexed |
| route_id |integer | not null, indexed |

Cheers is a joins table. Each cheer will belong to an author(User), and also to a Workout or Route (not both).

## Friends
| column name | data type | details |
|---|---|---|
| user_id | integer | not null, indexed |
| friend_id | integer | not null, indexed |

Friends is a joins table. It will link Users can have many Friends(Users) through this table.