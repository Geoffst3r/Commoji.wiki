***
# Users

### Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up through a page form.
* When I'm on the ```/signup``` page:
  * I would like to be able to enter an email, username, and password on a clearly organized form.
  * I would like the website to log me in after completing the sign-up form in order to immediately access the site's functionality.
  * When I enter invalid data on the sign-up form:
    * I would like the website to display a list of the validations I failed to meet, and then repopulate the form with the valid entries 
(excluding password) so that I may retry without needing to refill forms I entered valid data into.

### Log in
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
* When I'm on the ```/``` page:
  * I would like to be able to enter my email and password on a clearly organized form.
  * I would like the website to log me in after completing the sign-in form in order to immediately access the site's functionality.
  * When I enter invalid data on the log-up form:
    * I would like the website to display a list of the validations I failed to meet, and then repopulate the form with the valid entries (excluding password) so that I may retry without needing to refill forms I entered valid data into.

### **Demo User**
 * As an unregistered and unauthorized user, I would like an easily accessible and clear button on both the ```/signup``` and ```/``` pages to 
   allow me to visit the site as a guest without signing up or logging in.
  * When I'm on the ```/signup``` or ```/``` pages:
    * I can click on a Guest User button to log me in and allow me access as a logged in user.
      * I'll be able to test the site's features and functionality without needing to stop and enter credentials.

### Log Out 
* As a logged in user, I want to easily log out with a LogOut button on the navigation bar
* While on any page of the site:
 * I can log out of my account and be redirected to the home page showing recently asked questions.
   * So that I can easily log out to keep my information secure.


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

# Channels

## Viewing Channels 
* As a logged in and authorized user, I can view channels on servers I own and am a part of.
    * When I am on a server’s page, I can view all of the channels within that server.
 	* I can navigate to an individual channel and see the messages within it.
 		* So that I can see message and where best to chat for the topic I am interesting in.




## Creating Channels
* As a logged in and authorized user, I can create channels on any server I own.
		* When I click the new channel button, I can name and create a new channel.
 			* So that I can create channels of separate topics.

## Updating Channels
* As a logged in and authorized user, I can update the name of a channel on a server I own.
 	* When I click the edit button of a specific channel:
		* I can change the name of the channel to better fit what actually happens in there.

## Deleting Channels
* As a logged in and authorized user, I can delete a channel on a server I own.
    * When I click the delete button of a channel, it prompts for confirmation.
* 	* Clicking delete removes the channel and all messages within it.
	* So that channels which are no longer necessary can be removed. 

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
# Reactions
## Get Reactions:
* As a logged in user, I want to be able to see the reactions on a message.
  * When I'm on the `/channels/:serverId/:channelId` page:
    * I can see all Reactions on a message
## Post a Reaction
* As a logged in User, I want to be able to Post a Reaction to a message
  * When I am on the `/channels/:serverId/:channelId` page:
      * I can click a messages `+` symbol to add a reaction to a specific message
## Delete a Reaction
* As a logged in User, I want to be able to Delete a Reaction to a message I've posted
  * When I am on the `/channels/:serverId/:channelId` page:
      * I can click on the reaction I've posted to Delete a reaction
***

