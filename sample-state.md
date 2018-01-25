# Sample State

```javascript
{
  entities: {
    messages: {
      1: {
        id: 1,
        body: "Send a message through TeaMi",
        sender_id: 11,
        receiver_id: 25,
      },
      2: {
        id: 2,
        body: "I will also send a message through TeaMi",
        sender_id: 25,
        receiver_id: 11,
      }
    },
    users: {
      11: {
        id: 11,
        username: "lawrence",
        img_url: "insert profile pic here",
        friend_ids: [23, 25]
      }
      23: {
        id: 23,
        username: "peter",
        img_url: "insert profile pic here",
        friend_ids: [11]
      },
      25: {
        id: 25,
        username: "chris",
        img_url: "insert profile pic here",
        friend_ids: [11]
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"]
  },
  session: {
    currentUserId: 11
  }
}
```