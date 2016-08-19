<a name="MumbleClient"></a>

## MumbleClient(connection)
Mumble client API  

**Params**

- connection <code>MumbleConnection</code> - The underlying connection.


Instances should be created with Mumble.connect().


* [MumbleClient(connection)](#user-content-MumbleClient)
  * _Methods_
    * [authenticate(name, password, tokens)](#user-content-MumbleClient+authenticate)
    * [channelById(id)](#user-content-MumbleClient+channelById)
    * [channelByName(name)](#user-content-MumbleClient+channelByName)
    * [channelByPath(path)](#user-content-MumbleClient+channelByPath)
    * [disconnect()](#user-content-MumbleClient+disconnect)
    * [inputStream(options)](#user-content-MumbleClient+inputStream)
    * [inputStreamForUser(sessionId, options)](#user-content-MumbleClient+inputStreamForUser)
    * ~~[joinPath(path)](#user-content-MumbleClient+joinPath)~~
    * [outputStream(userid)](#user-content-MumbleClient+outputStream)
    * [sendMessage(message, recipients)](#user-content-MumbleClient+sendMessage)
    * [sendVoice(chunk)](#user-content-MumbleClient+sendVoice)
    * [userById(id)](#user-content-MumbleClient+userById)
    * [userByName(name)](#user-content-MumbleClient+userByName)
    * [userBySession(id)](#user-content-MumbleClient+userBySession)
    * [users()](#user-content-MumbleClient+users)
  * _Properties_
    * [connection](#user-content-MumbleClient+connection)
    * [ready](#user-content-MumbleClient+ready)
    * [rootChannel](#user-content-MumbleClient+rootChannel)
    * [user](#user-content-MumbleClient+user)
  * _Events_
    * ['channel-*' (channel, ...arguments)](#user-content-MumbleClient+event_channel-*)
    * ['channel-create' (channel)](#user-content-MumbleClient+event_channel-create)
    * ['error' (error)](#user-content-MumbleClient+event_error)
    * ['message' (message, user, scope)](#user-content-MumbleClient+event_message)
    * ['user-*' (user, ...arguments)](#user-content-MumbleClient+event_user-*)
    * ['user-connect' (user)](#user-content-MumbleClient+event_user-connect)

<a name="MumbleClient+authenticate"></a>

### mumbleClient.authenticate(name, password, tokens)
Authenticate on the server.  

**Params**

- name <code>string</code> - Username. Ignored for registered users who will use the username
     registered with the certificate.
- password <code>string</code> - Optional password. Required if the username is in use and certificate
     isn't supplied.
- tokens <code>Array.&lt;string&gt;</code> - list of ACL tokens to apply on connection


This method must be invoked to start the authentication handshake. Once the
handshake is done the client emits `initialized` event and the rest of the
functionality will be available.

<a name="MumbleClient+channelById"></a>

### mumbleClient.channelById(id)
Find a specific channel by its channel_id.  

**Params**

- id <code>number</code> - Channel ID to search for.

**Returns**: <code>Channel</code> - The channel found or undefined.  

<a name="MumbleClient+channelByName"></a>

### mumbleClient.channelByName(name)
Find a specific channel by its name.  

**Params**

- name <code>string</code> - Channel name to search for.

**Returns**: <code>Channel</code> - The first channel found or undefined.  

<a name="MumbleClient+channelByPath"></a>

### mumbleClient.channelByPath(path)
FInd a specific channel by its path.  

**Params**

- path <code>string</code> - Channel path

**Returns**: <code>Channel</code> - The channel found or undefined.  

<a name="MumbleClient+disconnect"></a>

### mumbleClient.disconnect()
Disconnects the client.  


<a name="MumbleClient+inputStream"></a>

### mumbleClient.inputStream(options)
Retrieves an audio input stream.  

**Params**

- options <code>Object</code> - Input stream options.

**Returns**: <code>MumbleInputSTream</code> - -
     Input stream for streaming audio to the server.  

<a name="MumbleClient+inputStreamForUser"></a>

### mumbleClient.inputStreamForUser(sessionId, options)
Allocates an input stream for a specific user session  

**Params**

- sessionId <code>number</code> | <code>Array</code> - Single user session ID or an array of those.
- options <code>Object</code> - Input stream options.

**Returns**: <code>MumbleInputStream</code> - Input stream  

<a name="MumbleClient+joinPath"></a>

### ~~mumbleClient.joinPath(path)~~
***Deprecated***

Join a channel specified by a Mumble URL  

**Params**

- path <code>string</code> - Path to join.


<a name="MumbleClient+outputStream"></a>

### mumbleClient.outputStream(userid)
Retrieves an audio output stream.  

**Params**

- userid <code>number</code> - Optional user session ID. Defines the user whose audio the stream will
     handle. If omitted the stream will output mixed audio.

**Returns**: <code>MumbleOutputStream</code> - -
     Output stream that can be used to stream the audio out.  

<a name="MumbleClient+sendMessage"></a>

### mumbleClient.sendMessage(message, recipients)
Sends a text message to recipients.  

**Params**

- message <code>string</code> - The text to send.
- recipients <code>Array.&lt;Object&gt;</code> - Target users.
    - .session <code>Array.&lt;number&gt;</code> - Session IDs of target users.
    - .channel_id <code>Array.&lt;number&gt;</code> - Channel IDs of target channels.


Previously a method with the same name was used to send raw Mumble protocol
messages.  Use [MumbleConnection#sendMessage](MumbleConnection#sendMessage) for that now.

<a name="MumbleClient+sendVoice"></a>

### mumbleClient.sendVoice(chunk)
Sends a raw voice frame to the server.  

**Params**

- chunk <code>Buffer</code> - 16bitLE PCM buffer of voice audio.


Consider using the streams.

<a name="MumbleClient+userById"></a>

### mumbleClient.userById(id)
Find a specific user by their user ID.  

**Params**

- id <code>number</code> - The user ID to search for.

**Returns**: <code>User</code> - The user found or undefined.  

User ID exists only on registered users. The ID will remain the same between
different sessions.

<a name="MumbleClient+userByName"></a>

### mumbleClient.userByName(name)
Find a specific user by its name.  

**Params**

- name <code>string</code> - User name to search for.

**Returns**: <code>User</code> - The user found or undefined.  

<a name="MumbleClient+userBySession"></a>

### mumbleClient.userBySession(id)
Find a specific user by their session ID.  

**Params**

- id <code>number</code> - The session ID to search for.

**Returns**: <code>User</code> - The user found or undefined.  

Every connected user has a session ID. The ID identifies the current
connection and will change when the user reconnects.

<a name="MumbleClient+users"></a>

### mumbleClient.users()
Returns all users currently connected to the server.  

**Returns**: <code>Array.&lt;User&gt;</code> - Users connected to the server  

<a name="MumbleClient+connection"></a>

### mumbleClient.connection
The internal [MumbleConnection](MumbleConnection) object.  


The connection object is used for the low level access to the Mumble
protocol. Most developers should find a higher level APIs for the
functionality on the [MumbleClient](#MumbleClient) class instead.

<a name="MumbleClient+ready"></a>

### mumbleClient.ready
Defines whether the connection has been succesffully handshaken.  


The connection is considered `ready` when the server handshake has been
processed and the initial ping has been received.

<a name="MumbleClient+rootChannel"></a>

### mumbleClient.rootChannel
The server root channel.  


<a name="MumbleClient+user"></a>

### mumbleClient.user
The current user.  


<a name="MumbleClient+event_channel-*"></a>

### Event: 'channel-*'
Emitted for the channel events.  

**Params**

- channel <code>Channel</code> - The channel that caused the event.
- ...arguments <code>\*</code> - The original event arguments.


The events on the [Channel](Channel) objects are available through the Client as
well. These events can be used to subscribe to the events on all the channels
at the same time.

**Example**  
```js
client.on( 'channel-move', function( channel ) {
    console.log( 'Channel ' + channel.name + ' was moved' );
});
```
<a name="MumbleClient+event_channel-create"></a>

### Event: 'channel-create'
Emitted when a new channel is created.  

**Params**

- channel <code>Channel</code> - The new channel.


<a name="MumbleClient+event_error"></a>

### Event: 'error'
Emitted for errors.  

**Params**

- error <code>MumbleError</code> - The error details.


This event MUST be handled or the error object is thrown instead which will
likely crash the node process with a proper error message.

<a name="MumbleClient+event_message"></a>

### Event: 'message'
Emitted when a text message is received.  

**Params**

- message <code>string</code> - The text that was sent.
- user <code>User</code> - The user who sent the message.
- scope <code>string</code> - The scope in which the message was received. 'user' if the message was
     sent directly to the current user or 'channel 'if it was received
     through the channel.


<a name="MumbleClient+event_user-*"></a>

### Event: 'user-*'
Emitted for the user events.  

**Params**

- user <code>User</code> - The user that caused the event.
- ...arguments <code>\*</code> - The original event arguments.


The events on the [User](User) objects are available through the Client as
well. These events can be used to subscribe to the events on all the users
at the same time.

**Example**  
```js
client.on( 'user-move', function( user ) {
    console.log( 'User ' + user.name + ' moved' );
});
```
<a name="MumbleClient+event_user-connect"></a>

### Event: 'user-connect'
Emitted when a new user connects to the server.  

**Params**

- user <code>User</code> - The connected user.


