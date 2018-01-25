# TeaMi Sample State

```javascript
{
  entities: {
    messages: {
      1: {
        id: 1,
        body: "Send a message through TeaMi",
        image_url: "send milk tea picture",
        sender_id: 11,
        receiver_id: 25,
      },
      2: {
        id: 2,
        body: "I will also send a message through TeaMi",
        image_url: "",
        sender_id: 25,
        receiver_id: 11,
      }
    },
    users: {
      11: {
        id: 11,
        username: "lawrence",
        img_url: "insert profile pic here",
      }
      23: {
        id: 23,
        username: "peter",
        img_url: "insert profile pic here",
      },
      25: {
        id: 25,
        username: "chris",
        img_url: "insert profile pic here",
      }
    },
    groups: {
      1: {
        id: 1,
        member_ids: [11, 23, 25]
      },
      2: {
        id: 2,
        member_ids: [11, 23]
      }
    },
    friends: {
      byUserId: {
        11: {
          25: {
            id: 25,
            username: "chris"
          },
          23: {
            id: 23,
            username: "peter"
          }
        }
      }  
    }
  },
  ui: {
    loading: true/false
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