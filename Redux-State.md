# Example Redux State

```javascript
{
   users: {
      1: {
         id: 1,
         username: "Demo",
         email: "demo@aa.io",
         server_ids: [1, 2],
         reaction_ids: [1, 3]
      },
      2: {
         id: 2,
         username: "first",
         email: "first@aa.io",
         server_ids: [],
         reaction_ids: [2]
      },
   },
   servers: {
      1: {
         id: 1,
         title: "Chores",
         description: "",
         channel_ids: [1, 2, 3, 4],
         user_id: 1
      },
      2: {
         id: 2,
         title: "Groceries",
         description: "Things I've eaten and need more of",
         channel_ids: [5, 6, 7, 8],
         user_id: 1
      },
   },
   channels: {
      1: {
         id: 1,
         description: "disinfect and rinse",
         server_id: 1,
         message_ids: [1, 2]
      },
      2: {
         id: 2,
         description: "disinfect and rinse",
         server_id: 1,
         message_ids: [3, 4, 5]
      },
      3: {
         id: 3,
         description: "",
         server_id: 1,
         message_ids: []
      },
      4: {
         id: 4,
         description: "Wash, Dry, Fold AND put it away, please",
         server_id: 1,
         message_ids: []
      },
      5: {
         id: 5,
         description: "organic, slightly green",
         server_id: 2,
         message_ids: []
      },
      6: {
         id: 6,
         description: "",
         server_id: 2,
         message_ids: []
      },
      7: {
         id: 7,
         description: "",
         server_id: 2,
         message_ids: []
      },
      8: {
         id: 8,
         description: "it better be crunchy",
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
