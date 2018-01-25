# TeaMi Routes

## Frontend Routes
* `/login`
* `/signup`
* `/chats` - goes to id of most recent chat
* `/chats/:id`

## API Endpoints

### users
* `GET /api/users` - returns info for user search
* `POST /api/users` - sign up

### session
* `GET /api/session` - login
* `DELETE /api/session` - logout

### chats
* `GET /api/chats` - get chats of user to show in sidebar
* `POST /api/chats` - create a new chat
* `GET /api/chats/:id` - get specific chat to show
* `PATCH/PUT /api/chats/:id` - update specific chat

### messages
* `GET /api/messages` - get most recent message of each chat to show in sidebar
* `GET /api/chats/:id/messages` - get messages of chat
* `POST /api/chats/:id/messages` - add new message to chat