## Functional Component Hierarchy

* `Root`
  * `App`
    * `MainPage`
    * `Footer`
      * `GitHub`
      * `LinkedIn`

**Note**: All components are rendered inside of `MainPage`

## Session

* `SessionFormContainer` + `SessionForm`
  * Route: `/#/login` and `/#/signup`
  * State: `errors.login`
  * Sign In
  * Sign Up
  * Demo Sign In

## Chat

* `ChatContainer` will hold all of these elements
  * Route: `/#/chats/:id`
  * State: `chats`

* `NavContainer`
  * Logout
  * TeaMí
  * New Chat Button

* `ChatListContainer`
  * Route: `/#/`
  * State: `chats`
  * Components:
    * `ChatsSearch`
    * `ChatList`
      * `ChatListItem`
        * Profile Pic
        * Chat Name
        * Timestamp
        * Most Recent Message

* `ChatHeaderContainer` + `ChatHeader`
  * Route: `/#/chats/:chatId`
  * State: `chats.chatId`
  * Name of Chat
  * HideSideBar Button

* `MessageContainer`
  * Route: `/#/chats/:chatId`
  * State: `messages`, `ui`
  * Components:
    * `MessageForm`
      * MessageInput
      * Upload Picture Button
    * `MessageListContainer`
      * `MessageListItem`
        * State: `messages.messageId`
        * Profile Pic
        * Message
        * Timestamp

* `ChatInfoContainer`
  * Routes: `/#/chats/:chatId`
  * State: `chats.chatId`, `ui`
  * Components:
    * `ChatInfo`
      * Chat Picture
      * Chat Name
    * `UserInfo`
      * `Teami Profile (GitHub)`
      * `Favorite Tea (LinkedIn)`
    * `UserSearch`
    * `ChatMemberList`
      * `ChatMemberListItem`
        * Profile Pic
        * Name

## NewChat

* `NewChatContainer`
* Routes: `/#/chats/new`
* State: `none`
* Components:
  * `NewChatHeader`
    * `UserSearch`
  *  `NewChatMain`

## UsersSearch (reused for creating a new chat)

* `UserSearchIndexContainer` + `UserSearchIndex`
  * Route: `/#/`
  * State: `ui`
  * Components:
    * `UserSearchIndexItem`
    * State: none (will be made with separate ajax)

## ChatsSearch

* `ChatSearchIndexContainer` + `ChatSearchIndex`
  * Route: `/#/`
  * State: `ui`
  * Components:
    * `ChatSearchIndexItem`
    * State: none (will be made with separate ajax)