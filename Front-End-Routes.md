# Front End Routes

## `/login`
### Log in page
This page displays a log in form

* `GET /login`
* `POST /login`

## `/signup`

### Sign up page
This page displays a signup form.

* `GET /signup`
* `POST /signup`

## `/`
### Home
This page displays all of the user's available servers, as well as the option to create a new server, log out and, view profile

* `GET /`

## `/servers/`
### Servers
This is a component that displays all the servers- a POST request is used to create a new server.

* `GET /servers` - Get the server list
* `POST /servers` - Create New Server

## `/servers/:serverId`
### Individual Servers 
This is a page that displays the channels within a servers, and opens to the #main channel- the server owner will be able to POST to create new channels.

* `GET /servers/:serverId` - Get the specific server


## `/servers/:serverId/channels/`
* `GET /servers/:serverId/channels` - Get the channels for the specific server
* `POST /servers/:serverId/channels` - Create new channel on  specific server

## `/servers/:serverId/channels/:channelId`
### Individual Channel
This will display a specific channel, which will display all of the messages of that channel with the most recent being on the bottom. 

* `GET /servers/:serverId/channels/:channelId` - Get the specific channel on a specific server

## TODO
Add routes for chat? Not sure how websockets would be related with routes

