WebSocket connections to the Malachi server are made on port 9001. Messages are sent in JSON format and have the following top-level syntax:

`{
   'type': message-type,
   'data': message-data
}`

The structure of `message-data` depends on the value of `message-type`.  The rest of this page deals with the various types of messages that can be sent and the corresponding structure of `message-data`.

* control (client->server): next slide, previous slide, next song, previous song, screen on/off
* service (client->server): add item, remove item, change item order
* search-query (client->server)
* search-result (server->client)
* view-update (server->client)