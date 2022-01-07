Hosted on Heroku

User Auth
> * a user will be able to sign up for an account. Once they sign up, they will be logged in automatically.
> * if the user has an account, they can sign in with the email/username that they signed up with, and their password.
> * attempting to log in with a username/email password combination that does not exist shows an 'invalid user' message.
> * a user will need to be logged in to access the features of this App...if the user is not logged in, the login page will be displayed.
> * demo login feature is available on the login page.
> * users will not be able to create an account with an email/username that an account has previously been created with.

## For all features listed below, the user has to be logged in
1. Servers 
> * Servers can be searched for, in addition to full CRUD functionality.
> * When a server is created, the user creating the server can choose the server image from a list of available emojis
2. Channels within Servers (To access the channels within the server, the user has to be a member of that server)
> * If the user is the creator of the server, they have full CRUD functionality for channels within the server.
3. Live Chat
> * Users can post within the channels of a server, respond to previously made posts/comments.
4. Emoji reactions to messages
> * Users may add/delete their own reaction to a message