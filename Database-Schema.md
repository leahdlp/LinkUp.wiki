## `users`
|**column name**|**data type**|**details**|
|---|---|---|
| `id` | integer | not null, primary key  |
| `name` | string |  |
| `username` | string | not null, indexed, unique  |
| `email` | string | not null, indexed, unique  |
| `password_digest` | string | not null  |
| `session_token` | string | not null, indexed, unique  |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
  * index on `:username, unique: true`
  * index on `:email, unique: true`
  * index on `:session_token, unique: true`

## `groups`
|**column name**|**data type**|**details**|
|---|---|---|
| `id` | integer | not null, primary key  |
| `name` | string | not null, indexed, unique  |
| `category_id` | integer |  |
| `location_id` | integer |  |
| `creator_id` | integer | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
  * index on `:name, unique: true`
  * `creator_id` references `groups`
  * `category_id` references `categories`
  * `location_id` references `locations`

## `members`
|**column name**|**data type**|**details**|
|---|---|---|
| `id` | integer | not null, primary key  |
| `group_id` | integer | not null, foreign_key, indexed |
| `user_id` | integer | not null, foreign_key, indexed |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
  * `group_id` references groups
  * `user_id` references users
  * index on `[:user_id, :group_id], unique: true`

## `events`
|**column name**|**data type**|**details**|
|---|---|---|
| `id` | integer | not null, primary key  |
| `name` | string | not null, indexed  |
| `group_id` | integer | not null, foreign_key, indexed |
| `creator_id` | integer | not null, foreign_key, indexed |
| `date` | datetime | not null, indexed |
| `time` | datetime | not null, indexed |
| `location_id` | integer | not null, indexed |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
  * `group_id` references `groups`
  * `creator_id` references `users`
  * index on `[:name, :group_id, :date, :time, :location], unique: true`

## `attendees`
|**column name**|**data type**|**details**|
|---|---|---|
| `id` | integer | not null, primary key  |
| `event_id` | integer | not null, indexed, unique |
| `attendee_id` | integer | not null, indexed, unique |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
  * `event_id` references `events`
  * `creator_id` references `users`
  * `attendee_id` references `users`
  * index on `[:event_id, :creator_id], unique: true`
  * index on `[:event_id, :attendee_id], unique: true`

## `calendars`
|**column name**|**data type**|**details**|
|---|---|---|
| `id` | integer | not null, primary key  |
| `event_id` | integer | not null, foreign key, indexed, unique |
| `group_id` | integer | not null, foreign key, indexed, unique  |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
  * `event_id` references `events`
  * `group_id` references `groups`
  * index on `:event_id, unique: true`

## `locations`
|**column name**|**data type**|**details**|
|---|---|---|
| `id` | integer | not null, primary key  |
| `city` | string | not null, indexed, unique |
| `state` | string | not null, indexed, unique |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
  * index on `[:city, :state], unique: true`

## `categories`
|**column name**|**data type**|**details**|
|---|---|---|
| `id` | integer | not null, primary key  |
| `name` | string | not null, indexed, unique |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
  * index on `:name, unique: true`