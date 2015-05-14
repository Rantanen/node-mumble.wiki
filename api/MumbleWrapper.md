<a name="MumbleWrapper"></a>
## MumbleWrapper()
Mumble client API  


Instances should be created with Mumble.connect().


* [MumbleWrapper()](#user-content-MumbleWrapper)
  * _Methods_
    * [authenticate(name, password)](#user-content-MumbleWrapper#authenticate)
    * [channelById(id)](#user-content-MumbleWrapper#channelById)
    * [channelByName(name)](#user-content-MumbleWrapper#channelByName)
    * [disconnect()](#user-content-MumbleWrapper#disconnect)
    * [inputStream()](#user-content-MumbleWrapper#inputStream)
    * [inputStreamForUser(sessionId)](#user-content-MumbleWrapper#inputStreamForUser)
    * ~~[joinPath()](#user-content-MumbleWrapper#joinPath)~~
    * [outputStream(userid)](#user-content-MumbleWrapper#outputStream)
    * [sendMessage(message)](#user-content-MumbleWrapper#sendMessage)
    * [sendVoice(chunk)](#user-content-MumbleWrapper#sendVoice)
    * [userById(id)](#user-content-MumbleWrapper#userById)
    * [userByName(name)](#user-content-MumbleWrapper#userByName)
    * [userBySession(id)](#user-content-MumbleWrapper#userBySession)
    * [users()](#user-content-MumbleWrapper#users)
  * _Properties_
    * [connection](#user-content-MumbleWrapper#connection)
    * [ready](#user-content-MumbleWrapper#ready)
    * [rootChannel](#user-content-MumbleWrapper#rootChannel)
    * [user](#user-content-MumbleWrapper#user)
  * _Events_
    * ['channel-*' (channel, ...arguments)](#user-content-MumbleWrapper#event_channel-*)
    * ['channel-create' (channel)](#user-content-MumbleWrapper#event_channel-create)
    * ['message' (message, user, scope)](#user-content-MumbleWrapper#event_message)
    * ['user-*' (user, ...arguments)](#user-content-MumbleWrapper#event_user-*)
    * ['user-connect' (user)](#user-content-MumbleWrapper#event_user-connect)

<a name="MumbleWrapper#authenticate"></a>
### mumbleWrapper.authenticate(name, password)
Authenticate on the server.  

**Params**
- name <code>String</code> - Username. Ignored for registered users who will use the username
     registered with the certificate.
- password <code>String</code> - Optional password. Required if the username is in use and certificate
     isn't supplied.


This method must be invoked to start the authentication handshake. Once the
handshake is done the client emits `initialized` event and the rest of the
functionality will be available.

<a name="MumbleWrapper#channelById"></a>
### mumbleWrapper.channelById(id)
Find a specific channel by its channelId.  

**Params**
- id <code>Number</code> - Channel ID to search for.

**Returns**: <code>Channel</code> - The channel found or undefined.  

<a name="MumbleWrapper#channelByName"></a>
### mumbleWrapper.channelByName(name)
Find a specific channel by its name.  

**Params**
- name <code>String</code> - Channel name to search for.

**Returns**: <code>Channel</code> - The channel found or undefined.  

<a name="MumbleWrapper#disconnect"></a>
### mumbleWrapper.disconnect()
Disconnects the client.  


<a name="MumbleWrapper#inputStream"></a>
### mumbleWrapper.inputStream()
Retrieves an audio input stream.  

**Returns**: <code>MumbleInputSTream</code> - -
     Input stream for streaming audio to the server.  

<a name="MumbleWrapper#inputStreamForUser"></a>
### mumbleWrapper.inputStreamForUser(sessionId)
Allocates an input stream for a specific user session  

**Params**
- sessionId <code>Number</code> | <code>Array</code> - Single user session ID or an array of those.


<a name="MumbleWrapper#joinPath"></a>
### ~~mumbleWrapper.joinPath()~~
***Deprecated***

Join a channel specified by a Mumble URL  


<a name="MumbleWrapper#outputStream"></a>
### mumbleWrapper.outputStream(userid)
Retrieves an audio output stream.  

**Params**
- userid <code>Number</code> - Optional user session ID. Defines the user whose audio the stream will
     handle. If omitted the stream will output mixed audio.

**Returns**: <code>MumbleOutputStream</code> - -
     Output stream that can be used to stream the audio out.  

<a name="MumbleWrapper#sendMessage"></a>
### mumbleWrapper.sendMessage(message)
Sends a text message to recipients.  

**Params**
- message <code>String</code> - The text to send.
  - .session <code>Array.&lt;Number&gt;</code> - Session IDs of target users.
  - .channelId <code>Array.&lt;Number&gt;</code> - Channel IDs of target channels.


Previously a method with the same name was used to send raw Mumble protocol
messages.  Use [MumbleConnection#sendMessage](MumbleConnection#sendMessage) for that now.

<a name="MumbleWrapper#sendVoice"></a>
### mumbleWrapper.sendVoice(chunk)
Sends a raw voice frame to the server.  

**Params**
- chunk <code>Buffer</code> - 16bitLE PCM buffer of voice audio.


Consider using the streams.

<a name="MumbleWrapper#userById"></a>
### mumbleWrapper.userById(id)
Find a specific user by their user ID.  

**Params**
- id <code>Number</code> - The user ID to search for.

**Returns**: <code>User</code> - The user found or undefined.  

User ID exists only on registered users. The ID will remain the same between
different sessions.

<a name="MumbleWrapper#userByName"></a>
### mumbleWrapper.userByName(name)
Find a specific user by its name.  

**Params**
- name <code>String</code> - User name to search for.

**Returns**: <code>User</code> - The user found or undefined.  

<a name="MumbleWrapper#userBySession"></a>
### mumbleWrapper.userBySession(id)
Find a specific user by their session ID.  

**Params**
- id <code>Number</code> - The session ID to search for.

**Returns**: <code>User</code> - The user found or undefined.  

Every connected user has a session ID. The ID identifies the current connection and will change when the user reconnects.

<a name="MumbleWrapper#users"></a>
### mumbleWrapper.users()
Returns all users currently connected to the server.  

**Returns**: <code>Array.&lt;User&gt;</code> - Users connected to the server  

<a name="MumbleWrapper#connection"></a>
### mumbleWrapper.connection
The internal [MumbleConnection](MumbleConnection) object.  


The connection object is used for the low level access to the Mumble
protocol. Most developers should find a higher level APIs for the
functionality on the {@MumbleWrapper} class instead.

<a name="MumbleWrapper#ready"></a>
### mumbleWrapper.ready
Defines whether the connection has been succesffully handshaken.  


The connection is considered `ready` when the server handshake has been
processed and the initial ping has been received.

<a name="MumbleWrapper#rootChannel"></a>
### mumbleWrapper.rootChannel
The server root channel.  


<a name="MumbleWrapper#user"></a>
### mumbleWrapper.user
The current user.  


<a name="MumbleWrapper#event_channel-*"></a>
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
<a name="MumbleWrapper#event_channel-create"></a>
### Event: 'channel-create'
Emitted when a new channel is created.  

**Params**
- channel <code>Channel</code> - The new channel.


<a name="MumbleWrapper#event_message"></a>
### Event: 'message'
Emitted when a text message is received.  

**Params**
- message <code>String</code> - The text that was sent.
- user <code>User</code> - The user who sent the message.
- scope <code>String</code> - The scope in which the message was received. 'user' if the message was
     sent directly to the current user or 'channel 'if it was received
     through the channel.


<a name="MumbleWrapper#event_user-*"></a>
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
<a name="MumbleWrapper#event_user-connect"></a>
### Event: 'user-connect'
Emitted when a new user connects to the server.  

**Params**
- user <code>User</code> - The connected user.


