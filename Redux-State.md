## Redux State 

```javascript
{
   users: {
      1: {
         id: 1,
         username: "DemoUser",
         email: "demo@demo.com"
      },
   },
   servers: {
      1: {
         id: 1,
         title: "ServerName",
         description: "A place to chat",
         userId: 1
      },
      2: {
         id: 2,
         title: "ServerName 2",
         description: "A place to chat when ServerName is boring.",
         userId: 1
      },
   },
   channels: {
      1: {
         id: 1,
         title: "Main",
         description: "Default Channel",
         userId: 1,
         serverId: 1,
         messages: {}
      },
      2: {
         id: 2,
         title: "Main",
         description: "Default Channel",
         userId: 1,
         serverId: 2,
         messages: {}
      },
      3: {
         id: 3,
         title: "Comics",
         description: "Place to talk about comics",
         userId: 1,
         serverId: 1,
         messages: {}
      },
      4: {
         id: 4,
         title: "Space",
         description: "Place to talk about space",
         userId: 1,
         serverId: 2,
         messages: {}
      },
      5: {
         id: 5,
         title: "Movies",
         description: "Place to talk about movies",
         userId: 1,
         serverId: 1,
         messages: {}
      }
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