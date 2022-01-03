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

-   **When I'm on the /channels@me/other_user_id page:**:

    -   I can access the DMs shared between self and the other person

## Create a new Direct Message in existing Thread:
As a logged in user, I want to be able to send a DM to someone else.

-   **When I'm on the /channels@me/other_user_id page:**

    -   I can send/create a message that will appear in the message thread
***