# HTML #
* `GET/` `StaticPagesController#root`

# API Endpoints #

### `Groups` ###
* `GET /api/groups` - returns a list of all groups all linking to group show pages
* `GET /api/groups/:id` - returns group information about the group as well as upcoming events, members, and photos
* `POST /api/groups` - create a new group
* `PATCH /api/groups/:id` - update a group
* `DELETE /api/groups/:id` - delete a group

### `Members` ###
* `POST /api/members` - join a group
* `DELETE /api/members/:id` - leave a group

### `Events` ###
* `GET /api/events` - returns a list of all events all linking to event show pages
* `GET /api/events/:id` - returns event information about the event (details, time, and location) as well as group name and attendees
* `POST /api/events` - create a new group
* `PATCH /api/events/:id` - update a group
* `DELETE /api/events/:id` - delete a group

### `Attendees` ###
* `POST /api/attendees` - RSVP for an event
* `DELETE /api/attendees/:id` - un-RSVP for an event

### `Users` ###
* `POST /api/users` - sign up

### `sessions` ###
* `POST /api/session` - log in
* `DELETE /api/session` - log out