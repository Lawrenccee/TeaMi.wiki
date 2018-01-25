# TeaMi Sample State

```javascript
{
  entities: {
    // current group messages
    messages: {
      1: {
        id: 1,
        body: "Send a message through TeaMi",
        image_url: "send milk tea picture",
        sender_id: 11,
      },
      2: {
        id: 2,
        body: "I will also send a message through TeaMi",
        image_url: "",
        sender_id: 25,
      }
    },
    // users on the sidebar that can be searched through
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
    // groups subscribed to, groups are 2 or more people
    groups: {
      1: {
        id: 1,
        name: "cool kids",
        group_pic: "picture url",
        member_ids: [11, 23, 25],
        preview: "first message goes here"
      },
      2: {
        id: 2,
        name: "peter",
        group_pic: "picture url",
        member_ids: [11, 23],
        preview: "first message goes here"
      }
    },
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