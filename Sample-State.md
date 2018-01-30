# TeaMi Sample State

```javascript
{
  entities: {
    // users 
    users: {
      11: {
        id: 11,
        username: "lawrence",
        img_url: "insert profile pic here",
      },
      23: {
        id: 23,
        username: "peter",
        img_url: "insert profile pic here",
      },
      25: {
        id: 25,
        username: "chris",
        img_url: "insert profile pic here",
      },
      27: {
        id: 27,
        username: "random user",
        img_url: "insert profile pic here",
      }
    },
    // chats you have
    chats: {
      1: {
        id: 1,
        name: "cool kids",
        chat_pic_url: "picture url",
        preview: "first message goes here",
        timestamp: "10/11/2018 11:30pm",
        member_ids: [11, 23, 25], // This is the current chat open
        messages: { // current chat has messages
          1: {
            id: 1,
            body: "Send a message through TeaMi",
            image_url: "send milk tea picture",
            author_id: 11,
            created_at: '10/11/2018 11:30pm'
          },
          2: {
            id: 2,
            body: "I will also send a message through TeaMi",
            image_url: "",
            author_id: 25,
            created_at: '10/11/2018 11:30pm'
          }
        }
      },
      2: {
        id: 2,
        name: "peter",
        chat_pic_url: "picture url",
        preview: "this is the most recent message",
        timestamp: "10/11/2018 11:30pm"
      }
    }
  },
  ui: {
    loading: true/false,
    sidebar_shown: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    message: ["message not sent, try again"]
  },
  session: {
    currentUserId: 11
  }
}
```