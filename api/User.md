<a name="User"></a>

## User(data, client)
**Params**

- data <code>Object</code> - User data.
- client <code>MumbleClient</code> - Mumble client that owns this user.


Single user on the server.


* [User(data, client)](#user-content-User)
  * _Methods_
    * [ban([reason])](#user-content-User+ban)
    * [canHear()](#user-content-User+canHear)
    * [canTalk()](#user-content-User+canTalk)
    * [inputStream()](#user-content-User+inputStream)
    * [isRegistered()](#user-content-User+isRegistered)
    * [kick([reason])](#user-content-User+kick)
    * [moveToChannel(channel)](#user-content-User+moveToChannel)
    * [outputStream([noEmptyFrames])](#user-content-User+outputStream)
    * [sendMessage(message)](#user-content-User+sendMessage)
    * [setComment(comment)](#user-content-User+setComment)
    * [setSelfDeaf(isSelfDeaf)](#user-content-User+setSelfDeaf)
    * [setSelfMute(isSelfMute)](#user-content-User+setSelfMute)
  * _Properties_
    * [channel](#user-content-User+channel)
    * [deaf](#user-content-User+deaf)
    * [hash](#user-content-User+hash)
    * [id](#user-content-User+id)
    * [mute](#user-content-User+mute)
    * [name](#user-content-User+name)
    * [prioritySpeaker](#user-content-User+prioritySpeaker)
    * [recording](#user-content-User+recording)
    * [selfDeaf](#user-content-User+selfDeaf)
    * [selfMute](#user-content-User+selfMute)
    * [session](#user-content-User+session)
    * [suppress](#user-content-User+suppress)
  * _Events_
    * ['disconnect'](#user-content-User+event_disconnect)
    * ['move' (oldChannel, newChannel, actor)](#user-content-User+event_move)
    * ['mute' (status)](#user-content-User+event_mute)
    * ['priority-speaker' (status)](#user-content-User+event_priority-speaker)
    * ['recording' (status)](#user-content-User+event_recording)
    * ['self-deaf' (status)](#user-content-User+event_self-deaf)
    * ['self-mute' (status)](#user-content-User+event_self-mute)
    * ['suppress' (status)](#user-content-User+event_suppress)

<a name="User+ban"></a>

### user.ban([reason])
Attempts to ban the user.  

**Params**

- [reason] <code>string</code> - The reason to ban the user for.


<a name="User+canHear"></a>

### user.canHear()
Checks whether the user can hear other people.  

**Returns**: <code>Boolean</code> - True if the user can hear.  

<a name="User+canTalk"></a>

### user.canTalk()
Checks whether the user can talk or not.  

**Returns**: <code>Boolean</code> - True if the user can talk.  

<a name="User+inputStream"></a>

### user.inputStream()
Returns an input stream for sending audio to the user.  

**Returns**: <code>MumbleInputStream</code> - Input stream.  

<a name="User+isRegistered"></a>

### user.isRegistered()
_true_ when the user is registered on the server.  

**Returns**: <code>Boolean</code> - _true_ if the user is registered.  

<a name="User+kick"></a>

### user.kick([reason])
Attempts to kick the user.  

**Params**

- [reason] <code>string</code> - The reason to kick the user for.


<a name="User+moveToChannel"></a>

### user.moveToChannel(channel)
Moves the user to a channel  

**Params**

- channel <code>Channel</code> | <code>string</code> - Channel name or a channel object


<a name="User+outputStream"></a>

### user.outputStream([noEmptyFrames])
Returns an output stream for listening to the user audio.  

**Params**

- [noEmptyFrames] <code>Boolean</code> - True to cut the output stream during silence. If the output stream
     isn't cut it will keep emitting zero-values when the user isn't
     talking.

**Returns**: <code>MumbleOutputStream</code> - Output stream.  

<a name="User+sendMessage"></a>

### user.sendMessage(message)
Sends a message to the user.  

**Params**

- message <code>string</code> - The message to send.


<a name="User+setComment"></a>

### user.setComment(comment)
Set the user&#x27;s comment. Displayed when user&#x27;s name is hovered over in client.  

**Params**

- comment <code>String</code> - The new comment


<a name="User+setSelfDeaf"></a>

### user.setSelfDeaf(isSelfDeaf)
Change a user&#x27;s self deafened state. (Obviously) only works on yourself.  

**Params**

- isSelfDeaf <code>Boolean</code> - The new self deafened state


<a name="User+setSelfMute"></a>

### user.setSelfMute(isSelfMute)
Change a user&#x27;s self muted state. (Obviously) only works on yourself.  

**Params**

- isSelfMute <code>Boolean</code> - The new self muted state


<a name="User+channel"></a>

### user.channel
User&#x27;s current channel.  


<a name="User+deaf"></a>

### user.deaf
_true_ when the user is deafened by an admin.  


<a name="User+hash"></a>

### user.hash
The hash of the user certificate  


<a name="User+id"></a>

### user.id
User ID  

**See**: User#session  

User ID is specified only for users who are registered on the server.
The user ID won't change when the user reconnects.

<a name="User+mute"></a>

### user.mute
_true_ when the user is muted by an admin.  


<a name="User+name"></a>

### user.name
User name  


<a name="User+prioritySpeaker"></a>

### user.prioritySpeaker
_true_ when the user is a priority speaker.  


<a name="User+recording"></a>

### user.recording
_true_ when the user is recording the conversation.  


<a name="User+selfDeaf"></a>

### user.selfDeaf
_true_ when the user has deafened themselves.  


<a name="User+selfMute"></a>

### user.selfMute
_true_ when the user has muted themselves.  


<a name="User+session"></a>

### user.session
Session ID  

**See**: User#id  

Session ID is present for all users. The ID specifies the current user
session and will change when the user reconnects.

<a name="User+suppress"></a>

### user.suppress
_true_ when the user is suppressed due to lack of
permissions.  


The user will be suppressed by the server if they don't have permissions
to speak on the current channel.

<a name="User+event_disconnect"></a>

### Event: 'disconnect'
Emitted when the user disconnects  


Also available through the client `user-disconnect` event.

<a name="User+event_move"></a>

### Event: 'move'
Emitted when the user moves between channels.  

**Params**

- oldChannel <code>Channel</code> - The channel where the user was moved from.
- newChannel <code>Channel</code> - The channel where the user was moved to.
- actor <code>[User](#User)</code> - The user who moved the channel or undefined for server.


<a name="User+event_mute"></a>

### Event: 'mute'
Emitted when the user is muted or unmuted by the server.  

**Params**

- status <code>Boolean</code> - True when the user is muted, false when unmuted.


Also available through the client `user-mute` event.

<a name="User+event_priority-speaker"></a>

### Event: 'priority-speaker'
Emitted when the user gains or loses priority speaker status.  

**Params**

- status <code>Boolean</code> - True when the user gains priority speaker status. False when they lose
     it.


Also available through the client `user-priority-speaker` event.

<a name="User+event_recording"></a>

### Event: 'recording'
Emitted when the user starts or stops recording.  

**Params**

- status <code>Boolean</code> - True when the user starts recording. False when they stop.


Also available through the client `user-recording` event.

<a name="User+event_self-deaf"></a>

### Event: 'self-deaf'
Emitted when the user deafens or undeafens themselves.  

**Params**

- status <code>Boolean</code> - True when the user deafens themselves. False when undeafening.


Also available through the client `user-self-deaf` event.

<a name="User+event_self-mute"></a>

### Event: 'self-mute'
Emitted when the user mutes or unmutes themselves.  

**Params**

- status <code>Boolean</code> - True when the user mutes themselves. False when unmuting.


Also available through the client `user-self-mute` event.

<a name="User+event_suppress"></a>

### Event: 'suppress'
Emitted when the user is suppressed or unsuppressed.  

**Params**

- status <code>Boolean</code> - True when the user is suppressed. False when unsuppressed.


Also available through the client `user-suppress` event.

