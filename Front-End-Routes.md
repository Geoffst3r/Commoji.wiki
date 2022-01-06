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

## `/channels/`
### Channels
This is a component that displays all the servers- a POST request is used to create a new server.

* `GET /channels` - Get the server list
* `POST /channels` - Create New Server

## `/channels/:serverId`
### Individual Servers 
This is a page that displays the channels within a servers, and opens to the #main channel- the server owner will be able to POST to create new channels.

* `GET /channels/:serverId` - Get the specific server

## `/channels/:serverId/`
* `GET /channels/:serverId/channels` - Get the channels for the specific server
* `POST /channels/:serverId/` - Create new channel on  specific server

## `/channels/:serverId/:channelId`
### Individual Channel
This will display a specific channel, which will display all of the messages of that channel with the most recent being on the bottom. 

* `GET /channels/:serverId/channels/:channelId` - Get the specific channel on a specific server

## TODO
Add routes for chat? Not sure how websockets would be related with routes

