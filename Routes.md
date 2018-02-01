# TeaMi Routes

## Frontend Routes
* `/login`
* `/signup`
* `/chats` - goes to id of most recent chat
* `/chats/new` - create a new chat view
* `/chats/:chatId`

## API Endpoints

### users
* `GET /api/users` - returns info for user search
* `GET /api/users/:userId` - get user Info
* `POST /api/users` - sign up
* `PATCH/PUT /api/users/:userId` - let user edit their information

### session
* `GET /api/session` - login
* `DELETE /api/session` - logout

### chatMembership
* `POST /api/chatMembership` - add member to an existing chat

### chats
* `GET /api/chats` - get chats of user to show in sidebar
* `POST /api/chats` - create a new chat
* `GET /api/chats/:id` - get specific chat to show, and messages
* `PATCH/PUT /api/chats/:id` - change chat name/image

### messages
* `POST /api/chats/:id/messages` - add new message to chat