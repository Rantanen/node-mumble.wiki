<a name="MumbleWrapper"></a>
## MumbleWrapper()
Mumble client API

Instances should be created with Mumble.connect().

**Kind**: global function  
**Emits**: <code>[message](#MumbleWrapper#event_message)</code>  

* [MumbleWrapper()](#MumbleWrapper)
  * [.users()](#MumbleWrapper#users) ⇒ <code>Array.&lt;User&gt;</code>
  * [.channelById(id)](#MumbleWrapper#channelById) ⇒ <code>Channel</code>
  * [.userById(id)](#MumbleWrapper#userById) ⇒ <code>User</code>
  * [.channelByName(name)](#MumbleWrapper#channelByName) ⇒ <code>Channel</code>
  * [.userByName(name)](#MumbleWrapper#userByName) ⇒ <code>User</code>
  * [.inputStreamForUser(sessionId)](#MumbleWrapper#inputStreamForUser)
  * [.authenticate(name, password)](#MumbleWrapper#authenticate)
  * [.sendMessage(name, data)](#MumbleWrapper#sendMessage)
  * [.outputStream(userid)](#MumbleWrapper#outputStream) ⇒ <code>MumbleOutputStream</code>
  * [.inputStream()](#MumbleWrapper#inputStream) ⇒ <code>MumbleInputSTream</code>
  * ~~[.joinPath()](#MumbleWrapper#joinPath)~~
  * [.sendVoice(chunk)](#MumbleWrapper#sendVoice)
  * [.disconnect()](#MumbleWrapper#disconnect)
  * [._userRemove()](#MumbleWrapper#_userRemove)
  * [._wrapEvents(source, prefix, events)](#MumbleWrapper#_wrapEvents)
  * ["message" (message, user, scope)](#MumbleWrapper#event_message)

<a name="MumbleWrapper#users"></a>
### mumbleWrapper.users() ⇒ <code>Array.&lt;User&gt;</code>
Returns all users currently connected to the server.

**Kind**: instance method of <code>[MumbleWrapper](#MumbleWrapper)</code>  
**Returns**: <code>Array.&lt;User&gt;</code> - - Users connected to the server  
<a name="MumbleWrapper#channelById"></a>
### mumbleWrapper.channelById(id) ⇒ <code>Channel</code>
Find a specific channel by its channelId.

**Kind**: instance method of <code>[MumbleWrapper](#MumbleWrapper)</code>  
**Returns**: <code>Channel</code> - - The channel found or undefined.  
**Params**
- id <code>Number</code> - Channel ID to search for.

<a name="MumbleWrapper#userById"></a>
### mumbleWrapper.userById(id) ⇒ <code>User</code>
Find a specific user by their user ID.

User ID exists only on registered users. The ID will remain the same between
different sessions.

**Kind**: instance method of <code>[MumbleWrapper](#MumbleWrapper)</code>  
**Returns**: <code>User</code> - - The user found or undefined.  
**Params**
- id <code>Number</code> - The user ID to search for.

<a name="MumbleWrapper#channelByName"></a>
### mumbleWrapper.channelByName(name) ⇒ <code>Channel</code>
Find a specific channel by its name.

**Kind**: instance method of <code>[MumbleWrapper](#MumbleWrapper)</code>  
**Returns**: <code>Channel</code> - - The channel found or undefined.  
**Params**
- name <code>String</code> - Channel name to search for.

<a name="MumbleWrapper#userByName"></a>
### mumbleWrapper.userByName(name) ⇒ <code>User</code>
Find a specific user by its name.

**Kind**: instance method of <code>[MumbleWrapper](#MumbleWrapper)</code>  
**Returns**: <code>User</code> - - The user found or undefined.  
**Params**
- name <code>String</code> - User name to search for.

<a name="MumbleWrapper#inputStreamForUser"></a>
### mumbleWrapper.inputStreamForUser(sessionId)
Allocates an input stream for a specific user session

**Kind**: instance method of <code>[MumbleWrapper](#MumbleWrapper)</code>  
**Params**
- sessionId <code>Number</code> | <code>Array</code> - Single user session ID or an array of those.

<a name="MumbleWrapper#authenticate"></a>
### mumbleWrapper.authenticate(name, password)
Authenticate on the server.

This method must be invoked to start the authentication handshake. Once the
handshake is done the client emits `initialized` event and the rest of the
functionality will be available.

**Kind**: instance method of <code>[MumbleWrapper](#MumbleWrapper)</code>  
**Params**
- name <code>String</code> - Username. Ignored for registered users who will use the username
     registered with the certificate.
- password <code>String</code> - Optional password. Required if the username is in use and certificate
     isn't supplied.

<a name="MumbleWrapper#sendMessage"></a>
### mumbleWrapper.sendMessage(name, data)
Sends a raw Mumble protocol message to the server.

Serializes and sends a protocol buffer message to the Mumble server. This
method can be used to invoke functionality not otherwise exposed by the API.
Shouldn't be needed for most operations.

**Kind**: instance method of <code>[MumbleWrapper](#MumbleWrapper)</code>  
**Params**
- name <code>String</code> - Protocol buffer message name.
     Reference mumble protocol buffer documentation:
     https://github.com/mumble-voip/mumble/blob/master/src/Mumble.proto
- data <code>Object</code> - JavaScript object representation of the protocol buffer message to
     serialize.

<a name="MumbleWrapper#outputStream"></a>
### mumbleWrapper.outputStream(userid) ⇒ <code>MumbleOutputStream</code>
Retrieves an audio output stream.

**Kind**: instance method of <code>[MumbleWrapper](#MumbleWrapper)</code>  
**Returns**: <code>MumbleOutputStream</code> - -
     Output stream that can be used to stream the audio out.  
**Params**
- userid <code>Number</code> - Optional user session ID. Defines the user whose audio the stream will
     handle. If omitted the stream will output mixed audio.

<a name="MumbleWrapper#inputStream"></a>
### mumbleWrapper.inputStream() ⇒ <code>MumbleInputSTream</code>
Retrieves an audio input stream.

**Kind**: instance method of <code>[MumbleWrapper](#MumbleWrapper)</code>  
**Returns**: <code>MumbleInputSTream</code> - -
     Input stream for streaming audio to the server.  
<a name="MumbleWrapper#joinPath"></a>
### ~~mumbleWrapper.joinPath()~~
***Deprecated***

Join a channel specified by a Mumble URL

**Kind**: instance method of <code>[MumbleWrapper](#MumbleWrapper)</code>  
<a name="MumbleWrapper#sendVoice"></a>
### mumbleWrapper.sendVoice(chunk)
Sends a raw voice frame to the server.

Consider using the streams.

**Kind**: instance method of <code>[MumbleWrapper](#MumbleWrapper)</code>  
**Params**
- chunk <code>Buffer</code> - 16bitLE PCM buffer of voice audio.

<a name="MumbleWrapper#disconnect"></a>
### mumbleWrapper.disconnect()
Disconnects the client.

**Kind**: instance method of <code>[MumbleWrapper](#MumbleWrapper)</code>  
<a name="MumbleWrapper#_userRemove"></a>
### mumbleWrapper._userRemove()
Remove the user from the internal collection.

Invoked when the server notifies us of user leaving.

**Kind**: instance method of <code>[MumbleWrapper](#MumbleWrapper)</code>  
<a name="MumbleWrapper#_wrapEvents"></a>
### mumbleWrapper._wrapEvents(source, prefix, events)
Wraps source events to be emitted from the Wrapper as well.

**Kind**: instance method of <code>[MumbleWrapper](#MumbleWrapper)</code>  
**Params**
- source <code>Object</code> - Original event source
- prefix <code>String</code> - Event prefix for the events the source emits.
- events <code>Array.&lt;String&gt;</code> - Events to delegate.

<a name="MumbleWrapper#event_message"></a>
### "message" (message, user, scope)
Emitted when a text message is received.

**Kind**: event emitted by <code>[MumbleWrapper](#MumbleWrapper)</code>  
**Params**
- message <code>String</code> - The text that was sent.
- user <code>User</code> - The user who sent the message.
- scope <code>String</code> - The scope in which the message was received. 'user' if the message was
     sent directly to the current user or 'channel 'if it was received
     through the channel.

