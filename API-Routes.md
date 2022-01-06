
## `/servers/`
### Servers

* `POST api/servers` - Create New Server

## `/servers/:serverId`
### Individual Servers 

* `PUT api/servers/:serverId` - Update Name of Server
* `DELETE api/servers/:serverId` - Delete Server and all of it's associated channels

## `/servers/:serverId/channels`

* `POST api/servers/:serverId/channels` - Create New Channel on Server

## `/servers/:serverId/channels/:channelId`
### Individual Channel

* `PUT api/servers/:serverId/channels/:channelId` - Update name of channel on server
* `DELETE api/servers/:serverId/channels/:channelId` - Delete Channel from server

