## Users
| **Column Name** | **Data Type** | **Details**                  |
|-------------|-----------|---------------------------|
| id          | String    | not null, primary key     |
| username    | String    | not null, indexed, unique |
| password    | String    | not null, indexed         |
* index on `username, unique: true`
* index on `password`

## Events
| **Column Name** | **Data Type** | **Details**                  |
|-------------|-----------|--------------------------------|
| id          | String    | not null, primary key          |
| title       | String    | not null                       |
| body        | Text      | not null                       |
| user_id     | Integer   | not null, indexed, foreign key |
| stop_id     | Integer   | not null, indexed, foreign key |
* index on `user_id`, references `users`
* index on `stop_id`, references `stops`

## Stops
| **Column Name** | **Data Type** | **Details**                  |
|-------------|-----------|---------------------------|
| id          | String    | not null, primary key     |
| stop_name   | String    | not null, indexed         |
| lat         | String    | not null, indexed         |
| lng         | String    | not null, indexed         |
| subway_line | String    | not null                  |
* index on `stop_name`
* index on `lat`
* index on `lng`

#### [<==Home](https://github.com/jonathanahern/subspotter/wiki)