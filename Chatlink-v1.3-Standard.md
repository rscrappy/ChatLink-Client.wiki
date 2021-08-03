# Requests:
```
GET /server_info
```
This request requires no authorization, and is simply used to gain more information about the server and its system for logging in.

The response is formatted as a JSON Dictionary with 6 keys. The keys are FILE_UPLOAD (bool), FILE_UPLOAD_LIMIT (int), DUAL_FIELD_LOGIN (bool), TRIPLE_FIELD_SIGNUP (bool), PASSKEY_FIELD_SIGNUP (bool), and INFO (str)

The first key is a Boolean representing if the server has support for uploading files/images/video, the second key is an integer representing the maximum file size in bytes that can be uploaded to the server

the third key is a Boolean representing if the server uses a two-field login system (Username and password) or not, the fourth key determines if it has an available signup system for a username, email, and password.

the fifth key determines if the server has a signup for simply an email, username, and passkey

The last key is a string that is shown to the user, it is a message from the server formatted in plain text.

a response would look like this:
```
{
"FILE_UPLOAD":true,
"FILE_UPLOAD_LIMIT":8000000,
"DUAL_FIELD_LOGIN":false,
"TRIPLE_FIELD_SIGNUP":false,
"PASSKEY_FIELD_SIGNUP":true,
"INFO":"This is my server!"
}
```

```
GET /dual_field_login
username: [username]
password: [passkey]
```
If the username and password are authorized, the server responds with a passkey in plain text. this is a temporary passkey to be used with all requests

```
GET /triple_field_signup
username: [username]
password: [password]
email: [email]
```
The server will respond with a message for the user to see in plain text, specifying further signup options or its success/failure

```
GET /passkey_field_signup
username: [username]
passkey: [passkey]
email: [email]
```
The server will respond with a message for the user to see in plain text, specifying further signup options or its success/failure

```
GET /messages_raw
passkey: [passkey]
channel: [channel_id]
```
if the passkey is authorized, it will return a JSON representation of the cached messages to be parsed.

if the channel is optionally specified, it will return the json for that specific channel, if not, it will send to the default channel.

Servers usually handle a limit of 60 of these requests per minute.

The JSON will be formatted as a list of lists, each list within the list represents a message, it starts with the author name, followed by the origination of the message represented by an integer, the message content, and finally the type of message, either `file_link` or `text`. The message content may contain pre-parsed HTML script to display such things as images.

```
GET /messages
passkey: [passkey]
channel: [channel_id]
```

if the passkey is authorized, it will return a parsed HTML script with all of the messages that can be directly dropped into a page.

if channel is specified optionally, it will return the parsed HTML for that specific channel, if not, it will default to the system default channel.

Servers usually handle a limit of 60 of these requests per minute

```
PUT /message
passkey: [passkey]
channel: [channel_id]

[Message Content]
```

If the passkey is authorized, the request content will be added to the messages and sent to all linked chats. If the channel id is specified, it will send to that specific channel, if not, it will send to the default channel.

```
PUT /file
passkey: [passkey]
content-size: [size in bytes]

[file_contents]
```
If the passkey is authorized, the server will respond with a useable file link for the client to send in chats, if the file is too large, the server will 
respond with plain text simply stating `false`

```
GET /channels
passkey: [passkey]
```

If the passkey is authorized, the server will return a json list of lists with each list first containing the channel name, followed by its unique ID.

```
PUT /file_link
passkey: [passkey]
channel: [channel_id]

[Link to image/file]
```

If the passkey is authorized, the request content will be added to the messages and sent to all linked chats as a file. If the channel id is specified, it will send to that specific channel, if not, it will send to the default channel.


```
GET /users
passkey: [passkey]
```

If the passkey is authorized, it will return a JSON formatted list of lists containing Online Users and their Unique Identifying Integers. Each list has the name of the user, and their UII in that order.

```
GET /user
passkey: [passkey]
```

Will return data about the user with the specified passkey. The data is returned in a JSON format with a list first containing a unique identifier depending on the linked chat, and the User's linked name.

```
GET /message_stream
passkey: [passkey]
```
if the passkey is authorized, it will return the Server address for a message stream connection. See message stream for more information



# Message Stream

The Message Stream system is a way to make message sending and receiving faster and more server efficient. It is based on WebSockets, and a message from the client to the server indicates a sent message, and a message from the server to the client indicates a received message. Message Streams account for all channels that are enabled through chatlink. 

Upon Connection, the client will send a JSON message to the server, containing its passkey like so:
```JSON
{
"type":"connection",
"content": {
    "passkey":"[client_passkey]"
}
}
```
If the server declines the passkey, it will close the connection, if the passkey is accepted the server will respond with a bulk message to fill up any messages received while not online.
```JSON
{
"type":"connection_accept",
"content": {
    "messages": [
        {"message_type":"text", "sender":"sender_name", "sender_id":"sender_id", "channel_id":0001, "content":"Hello, World!"}]
}
}
```

## Sending Messages
To send a message, simply send a JSON object to the server in the following format:
```JSON
{
"type":"message",
"content": {
    "message_type":"(message type)",
    "sender":"(sender name)",
    "sender_id":"(sender id)",
    "channel_id":"(channel id)",
    "content": "(message content)"
}
}
```
The message type can be any of the following
```
text
file_link
```
If the channel ID is not specified, then the message is sent to the default channel.

## Receiving Messages
Each message being received from the server will have the exact same format as above, just simply coming from the server.

## Disconnecting
To disconnect nicely, send this to the server:
```JSON
{
"type":"disconnect",
"content": {}
}
```