Create this class by invoking ```Mumble.connect()``` and listening for it's callback. This is a connection to the mumble server you specified earlier and on which you now can work.

## Index

 * Methods
   * [Connection.inputStream()](#connectioninputstream)
   * [Connection.outputStream([sessionId])](#connectionoutputstreamsessionid)
   * [Connection.authenticate(username[, password])](#connectionauthenticateusername-password)
   * [Connection.joinPath(path)](#connectionjoinpathpath)
   * [Connection.disconnect()](#connectiondisconnect)
   * [Connection.userByName(name)](#connectionuserbynamename)
   * [Connection.channelByName(name)](#connectionchannelbynamename)
   * [Connection.userById(userId)](#connectionuserbyiduserid)
   * [Connection.channelById(channelId)](#connectionchannelbyidchannelid)
   * [Connection.users()](#connectionusers)
   * [Connection.sendMessage(type, data)](#connectionsendmessagetype-data)
   * [Connection.sendVoice(chunk)](#connectionsendvoicechunk)
 * Attributes
   * [Connection.ready](#connectionready)
   * [Connection.connection](#connectionconnection)
   * [Connection.rootChannel](#connectionrootchannel)
   * [Connection.user](#connectionuser)
 * Events
   * [Event: ready](#event-ready)
   * [Event: message](#event-message)
   * [Event: user-move](#event-user-move)
   * [Event: user-mute](#event-user-mute)
   * [Event: user-self-mute](#event-user-self-mute)
   * [Event: user-self-deaf](#event-user-self-deaf)
   * [Event: user-suppress](#event-user-suppress)
   * [Event: user-recording](#event-user-recording)
   * [Event: user-priority-speaker](#event-user-priority-speaker)
   * [Event: user-connect](#event-user-connect)
   * [Event: user-disconnect](#event-user-disconnect)
   * [Event: channel-rename](#event-channel-rename)
   * [Event: channel-links-add](#event-channel-links-add)
   * [Event: channel-links-remove](#event-channel-links-remove)
   * [Event: channel-move](#event-channel-move)
   * [Event: channel-create](#event-channel-create)
   * [Event: channel-remove](#event-channel-remove)

## Methods

### Connection.inputStream()

This method will return a *new* inputStream you can use to send voice to the server with.

Please note that everytime you invoke this method a new inputStream will be created so save a reference to it instead of invoking this method repeatedly.

You may then send audio to the server by piping **48.000Hz, mono, signed 16 bit little endian integer** audio chunks to the server.

For example an easy loopback would look like this:

```javascript
var outputStream = connection.outputStream(); // Create new output stream
var inputStream = connection.inputStream(); // Create new input stream
outputStream.pipe(inputStream); // Send all audio we receive directly back to the server, thus creating a loopback
```

### Connection.outputStream([sessionId])

Will create a *new* outputStream emitting audio received from the server.

Please take a look at ```connection.inputStream()``` for further information.

#### Parameters
 * **userId**: *Optional* id of the session of a user to receive specific voice from. When you specify this parameter, only the audio from this specific users session will be received.

### Connection.authenticate(username[, password])

Authenticate on the server. Without invoking this method first, you will not join the server and can not operate on it.

#### Parameters
 * **username**: Username to connect with
 * **password**: Optionally specify a password if the server is password-proteced.

### Connection.joinPath(path)

Join a channel on the server.

#### Parameters

 * **path**: The path to join. This is an array containing the URI-encoded channel names in top-down order. So if you want to join "Root/Lorem/Ipsum/Dolor", this would be ```['Root', 'Lorem', 'Ipsum', 'Dolor']```

### Connection.disconnect()

Will have you disconnected from the server.

### Connection.userByName(name)

Find a specific user by his/her username. The returned value will be of type ```User```. Have a look at the documentation of the User class.

If no such user was found ```undefined``` will be returned.

#### Parameters
 * **name**: Name of the user to look up.

### Connection.channelByName(name)

Find a specific channel by it's name. The returned value will be of type ```Channel```. Also have a look at the documentation for the Channel class.

#### Parameters
 * **name**: Name of the channel to look up.

### Connection.userById(userId)

Find a specific user by his/her userId. The returned value will be of type ```User```. Also have a look at the documentation for the User class.

#### Parameters
 * **userId**: Id of the user to look up.

### Connection.channelById(channelId)

Find a specific channel by it's channelId. The returned value will be of type ```Channel```. Also have a look at the documentation for the Channel class.

#### Parameters
 * **channelId**: Id of the channel to look up.

### Connection.users()

This will return an array containing all users currently connected to the server.

### Connection.sendMessage(type, data)

Will send a raw message to the server. I.e. invoke a message on the socket directly. Have a look at the ```MumbleConnection``` class for further documentation. You will most probably not need this unless you want to do manipulations on the protocol manually.

### Connection.sendVoice(chunk)

Please consider using the input- and outputStreams instead. This will send a chunk of raw audio directly to the server.

#### Parameters
 * **chunk**: The chunk of audio to send as unencoded raw audio. Should be **48.000Hz, mono, signed 16 bit little endian integer** audio.


## Attributes

### Connection.ready

When the connection is ready, all users and channels were fetched and the initial *ServerSync* was sent, this boolean will be *true*, otherwise *false*.

### Connection.connection

This is a reference to the underlying ```MumbleConnection```. Please have a look at it's sourcecode for documentation. You will most likely never need this.

### Connection.rootChannel

A reference to the root channel of the server. This is an instance of the Channel class. Will only be accessible after the "ready" event was fired.

### Connection.user

Your own user. Will only be accessible after the "ready" event was fired.

## Events

### Event: ready

```function() { ... }```

Emitted once the connection is ready, all users and channels were fetched and the initial *ServerSync* was sent.

### Event: message

```function(message, user, scope) { ... }```

Fired when a message was received.

#### Parameters
 * **message**: The text that was sent.
 * **user**: The user who sent this message.
 * **scope**: 'private' if this was a private message sent directly to you or 'channel' if this was a message sent to your channel.

### Event: user-move

```function(user, oldChannel, newChannel) { ... }```

Fired once a user moved from one channel to another.

#### Parameters
 * **user**: User who moved.
 * **oldChannel**: Channel the user left.
 * **newChannel**: Channel the user entered.

### Event: user-mute

```function(user, muted) { ... }```

Fired once a user was muted or unmuted.

#### Parameters
 * **user**: User whos status has changed.
 * **muted**: *true* if the user is now muted and *false* otherwise.

### Event: user-self-mute

```function(user, muted) { ... }```

Fired whenever a user muted or unmuted himself.

#### Parameters
 * **user**: User whos status has changed.
 * **muted**: *true* if the user is now muted and *false* otherwise.

### Event: user-self-deaf

```function(user, deaf) { ... }```

Fired whenever a user deafened or undeafened himself.

#### Parameters
 * **user**: User whos status has changed.
 * **muted**: *true* if the user is now deafened and *false* otherwise.

### Event: user-suppress

```function(user, suppressed) { ... }```

This event will be cast whenever a user was suppressed or unsuppressed.

#### Parameters
 * **user**: User whos status has changed.
 * **suppressed**: *true* if the user is now suppressed and *false* otherwise.

### Event: user-recording

```function(user, recording) { ... }```

Fired whenever a user started or stopped recording.

#### Parameters
 * **user**: User whos status has changed.
 * **recording**: *true* if the user is now recording and *false* otherwise.

### Event: user-priority-speaker

```function(user, priority) { ... }```

When a user gains or loses priority-speaker status.

#### Parameters
 * **user**: User whos status has changed.
 * **priority**: *true* if the user is now priority speaker and *false* otherwise.

### Event: user-connect

```function(user) { ... }```

Will be fired when a new user connected.

#### Parameters
 * **user**: The user who has just connected.


### Event: user-disconnect

```function(user) { ... }```

Will be fired when a new user disconnected.

#### Parameters
 * **user**: The user who has just disconnected.

### Event: channel-rename

```function(channel, oldName, newName) { ... }```

Whenever a channel was renamed, this event will be fired.

#### Parameters
 * **channel**: The channel which was renamed.
 * **oldName**: The old name.
 * **newName**: The new name.

### Event: channel-links-add

```function(channel, links) { ... }```

Fired, when new links were added to a channel.

#### Parameters
 * **channel**: The channel which got new links.
 * **links**: An array containing all new links.

### Event: channel-links-remove

```function(channel, links) { ... }```

Fired, when links were removed from a channel.

#### Parameters
 * **channel**: The channel which got links removed.
 * **links**: An array containing all links that were removed.

### Event: channel-move

```function(channel, oldParent, newParent) { ... }```

When a channel gets moved, this event will be fired.

#### Parameters
 * **channel**: The channel which got moved.
 * **oldParent**: The old parent of this channel.
 * **newParent**: The new parent of this channel (The channel it was moved into).

### Event: channel-create

```function(channel) { ... }```

Emitted whenever a new channel was created.

#### Parameters
 * **channel**: The newly created channel.

### Event: channel-remove

```function(channel) { ... }```

Emitted whenever a new channel was removed.

#### Parameters
 * **channel**: The former channel.
