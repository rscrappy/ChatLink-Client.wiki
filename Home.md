ChatLink is a standard for chat linking via clients. This client is for ChatLink v1.1

# Requests:
```
GET /messages_raw
passkey: [passkey]
```
if the passkey is authorized, it will return a JSON representation of the cached messages to be parsed.

Servers usually handle a limit of 60 of these requests per minute.

The JSON will be formatted as a list of lists, each list within the list represents a message, it starts with the author name, followed by the origination of the message represented by an integer, and finally the message content. The message content may contain pre-parsed HTML script to display such things as images.

```
GET /messages
passkey: [passkey]
```

if the passkey is authorized, it will return a parsed HTML script with all of the messages that can be directly dropped into a page.

Servers usually handle a limit of 60 of these requests per minute

```
PUT /message
passkey: [passkey]

[Message Content]
```

If the passkey is authorized, the request content will be added to the messages and sent to all linked chats.


```
PUT /file_link
passkey: [passkey]

[Link to image/file]
```

If the passkey is authorized, the request content will be added to the messages and sent to all linked chats as a file.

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