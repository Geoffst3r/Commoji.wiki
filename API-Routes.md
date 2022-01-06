
## `/api/channels/`
### Servers

* `POST /api/channels` - Create New Server

## `/channels/:serverId`
### Individual Servers 

* `GET /api/channels/:serverId` - Access a particular server
* `PUT /api/channels/:serverId` - Update Name of Server
* `DELETE /api/channels/:serverId` - Delete Server and all of it's associated channels

## `/api/channels/:serverId/`

* `POST /api/channels/:serverId/` - Create New Channel on Server

## `/api/channels/:serverId/:channelId`
### Individual Channel

* `GET /api/channels/:serverId/:channelId` - Access a particular channel of a server and its messages
* `PUT /api/channels/:serverId/:channelId` - Update name of channel on server
* `DELETE api/channels/:serverId/:channelId` - Delete Channel from server and all of its associated messages

## `/api/channels/:serverId/:channelId/`
### Messages

* `POST /api/channels/:serverId/:channelId/` - Add a message to a channel

## `/api/messages/:messageId/:reaction`
### 
* `GET /api/messages/:messageId/:reaction` - Get all reactions from a message
* `POST /api/messages/:messageId/:reaction` - Add a reaction to a message




