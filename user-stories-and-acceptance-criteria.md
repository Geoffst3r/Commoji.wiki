***

# Servers

### View Servers
* As a logged in user, I want to be able to view a selection servers via a persistent sidebar:
    * I can view the servers which I am a member of
    * I can click “explore public-servers” to see a list of servers
        * So that I can access the channels within these servers

### Create Servers
* As a logged in user, I want to be able to create new servers. I can do so by clicking the “+” for creation of a new server on the sidebar when I'm viewing the new server modal:
    * I can choose a name for my new server and then press “create”.
        * I am redirected to my server page, which contains a pre-made “general” channel within it at ```channels/:serverId/:channelId``` page…
            * so that I can start making more channels and interacting with people who I invite to the new server

### Update A Server
* As a logged in owner of a server, I can edit the server name.
    * When I'm on ```/channels/:serverId``` page...
        * I can chose to edit the server name
            * So that I can clarify or change any part of my question.

### Delete a Server
* As a logged in owner of the server, I can delete the server.
    * When I am on ```/channels/:serverId``` page...
        * I can chose to click a delete button …
            * Which well then pop up a confirm model...
                * So I may remove the server from existence, along with all channels within it.

### Invite Users to My Server
* As a member of a server ( not necessarily owned by me) I can invite user to join a server.
    * When I am on ```/channels/:serverId``` page...
        * I can click “Invite people” on the server sidebar
            * Which will then trigger a modal to appear, allowing me to type in a username
                * so that I may invite my friends to join server.


***

# Live Chat
## Create A Message
* As a logged in User, I want to be able to post a Message with a input field in the channel im in
  * When I'm on the `/channels/:serverId/:channelId` page 
    * I can write and submit a new Message
      * So that I can share my Message
## View Message
* As a logged in User, I want to be able to view any message in a individuale channel
  * When I'm on the `/channels/:serverId/:channelId`
    * I can view all the past messages by scrolling up and the messages go in latest to oldest order
      * So that I can read others recent messages
## Delete Message
* As a logged in User, I want to be able to delete a message I posted with a modal
  * When I am on the `/channels/:serverId/:channelId` i can go to my message and delete it
      * So that I can read and I can delete the message
***
# Direct Messaging
## Get All Direct Messages:
As a logged in user, I want to be able to access the Direct Messages (DM) shared between self and others.

-   **When I'm on the /channels@me page:**

    -   I can access a list of people I shared messages with recently, and a `+` symbol to create a new DM

## Create a new Direct Message Thread:
As a logged in user, I want to be able to send a DM to someone else.

-   **When I'm on the /channels@me page:**

    -   I can specify which user to start a DM thread with, and be redirected to that page (/channels@me/other_user_id)

## Get Direct Message page between self and another person:
As a logged in user, I want to be able to access DMs between self and someone else.

-   **When I'm on the /channels@me/other_user_id page:**

    -   I can access the DMs shared between self and the other person

## Create a new Direct Message in existing Thread:
As a logged in user, I want to be able to send a DM to someone else.

-   **When I'm on the /channels@me/other_user_id page:**

    -   I can send/create a message that will appear in the message thread
***

