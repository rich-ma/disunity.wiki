# HTML
* `GET /` StaticPagesController#root

# API Endpoints
`users`
  * `POST /api/users/` - signup

`session`
  * `POST /api/session` - login
  * `DELETE /api/session` - logout

`servers`
  * `GET /api/servers` - fetch servers for current_user
  * `POST /api/servers` - create a new server with current_user as admin
  * `EDIT /api/servers/:id` - edit a server if current_user is admin
  * `DELETE /api/servers/:id` - delete a server if current_user is admin

`channels`
  * `POST /api/channels` - create a channel with a server_id, or none for a dm
  * `PATCH /api/channels/:id` - edit a channel
  * `DELETE /api/channels/:id` - delete a channel

`messages`
  * `POST /api/channels/:channel_id/messages` - create a message with a channel_id
  * `PATCH /api/messages/:id` - edit a message
  * `DELETE /api/messages/:id` - delete a message

`channel_memberships`
  * `POST /api/servers/:id` - create a joins table row for a user to a channel
  * `DELETE /api/servers/:id` - removes a user from a channel

`friendships`
  * `POST /api/users/:id` - create a joins table row for user1 to user2
  * `DELETE /api/users/:id` - removes a user friendship

