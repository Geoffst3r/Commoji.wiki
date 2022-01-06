# Example Redux State

```javascript
{
   users: {
      1: {
         id: 1,
         username: "Demo",
         email: "demo@aa.io"
      },
      2: {
         id: 2,
         username: "first",
         email: "first@aa.io"
      },
   },
   servers: {
      1: {
         id: 1,
         title: "Chores",
         description: "",
         channel_ids: [1, 2, 3, 4]
      },
      2: {
         id: 2,
         title: "Groceries",
         description: "Things I've eaten and need more of",
         channel_ids: [5, 6, 7, 8]
      },
   },
   channels: {
      1: {
         id: 1,
         title: "Kitchen counters",
         description: "disinfect and rinse",
         complete: false,
         server_id: 1,
         message_ids: [1, 2]
      },
      2: {
         id: 2,
         title: "Clean toilet",
         description: "disinfect and rinse",
         complete: false,
         server_id: 1,
         message_ids: [3, 4, 5]
      },
      3: {
         id: 3,
         title: "Vacuum living room",
         description: "",
         complete: true,
         server_id: 1,
         message_ids: []
      },
      4: {
         id: 4,
         title: "Laundry",
         description: "Wash, Dry, Fold AND put it away, please",
         complete: false,
         server_id: 1,
         message_ids: []
      },
      5: {
         id: 5,
         title: "Bananas",
         description: "organic, slightly green",
         complete: false,
         server_id: 2,
         message_ids: []
      },
      6: {
         id: 6,
         title: "Eggs",
         description: "",
         complete: false,
         server_id: 2,
         message_ids: []
      },
      7: {
         id: 7,
         title: "Bread",
         description: "",
         complete: false,
         server_id: 2,
         message_ids: []
      },
      8: {
         id: 8,
         title: "Peanut Butter",
         description: "it better be crunchy",
         complete: false,
         server_id: 2,
         message_ids: []
      },
   },
   messages: {
      1: {
         id: 1,
         message: 'message contetnt',
         channel_id: 1,
         user_id: 1,
         reaction_ids: [1, 2]
   },
      2: {
         id: 2,
         message: 'another meaningful message',
         channel_id: 1,
         user_id: 1,
         reaction_ids: [3]
   },
      3: {
         id: 3,
         message: 'some stuff',
         channel_id: 2,
         user_id: 1,
         reaction_ids: []
   },
      4: {
         id: 4,
         message: 'hello world',
         channel_id: 2,
         user_id: 1,
         reaction_ids: []
   },
      5: {
         id: 5,
         message: 'hi',
         channel_id: 2,
         user_id: 1,
         reaction_ids: []
   },
   reactions: {
      1: {
         id: 1,
         message_id: 1,
         user_id: 1,
         reaction: ':frown'
      },
      2: {
         id: 2,
         message_id: 1,
         user_id: 2,
         reaction: ':smile'
      },
      3: {
         id: 3,
         message_id: 2,
         user_id: 1,
         reaction: ':rocket'
      },
   },
   session: {
      user: {
         id: 1,
         name: 'Demo'
      }
   },
   errors: [
         "Unauthorized",
         "Incorrect username/password combination",
         "Title cannot exceed 20 characters in length"
      ]
}
```
