## Users
|**column name**|**data type**|**details**|
|---|---|---|
| `id` | integer | not null, primary key  |
| `username` | string | not null, indexed, unique  |
| `email` | string | not null, indexed, unique  |
| `password_digest` | string | not null  |
| `session_token` | string | not null, indexed, unique  |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
  * index on [:user_id, :group_id], unique: true
  * index on [:user_id, :group_id], unique: true

## Groups
|**column name**|**data type**|**details**|
|---|---|---|
| `id` | integer | not null, primary key  |
| `name` | string | not null, indexed, unique  |
| `creator_id` | integer | not null, indexed, unique |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
  * group_id references groups
  * user_id references users

## Members
|**column name**|**data type**|**details**|
|---|---|---|
| `id` | integer | not null, primary key  |
| `group_id` | integer | not null, foreign_key, indexed |
| `user_id` | integer | not null, foreign_key, indexed |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
  * group_id references groups
  * user_id references users
  * index on [:user_id, :group_id], unique: true

## Events
|**column name**|**data type**|**details**|
|---|---|---|
| `id` | integer | not null, primary key  |
| `name` | string | not null, indexed, unique |
| `group_id` | integer | not null, foreign_key, indexed, unique |
| `creator_id` | integer | not null, foreign_key, indexed, unique |
| `date` | datetime | not null |
| `time` | datetime | not null |
| `location` | string | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

## Attendees
|**column name**|**data type**|**details**|
|---|---|---|
| id | integer | not null, primary key  |
| name | string | not null, indexed, unique  |
| creator_id | integer | not null, indexed, unique |
| created_at | datetime | not null |
| updated_at | datetime | not null |

## Calendar (joins between users and events)
||**column name**|**data type**|**details**|
|---|---|---|
| `id` | integer | not null, primary key  |
| `event_id` | integer | not null, foreign key, indexed, unique  |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |