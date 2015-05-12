<a name="User"></a>
## User()

Single user on the server.


* [User()](#user-content-User)
  * _Methods_
    * [moveToChannel(channel)](#user-content-User#moveToChannel)
    * [sendMessage(message)](#user-content-User#sendMessage)
    * [outputStream([noEmptyFrames])](#user-content-User#outputStream)
    * [inputStream()](#user-content-User#inputStream)
    * [canTalk()](#user-content-User#canTalk)
    * [canHear()](#user-content-User#canHear)
  * _Events_
    * ['disconnect'](#user-content-User#event_disconnect)
    * ['mute' (status)](#user-content-User#event_mute)
    * ['self-mute' (status)](#user-content-User#event_self-mute)
    * ['self-deaf' (status)](#user-content-User#event_self-deaf)
    * ['suppress' (status)](#user-content-User#event_suppress)
    * ['recording' (status)](#user-content-User#event_recording)
    * ['priority-speaker' (status)](#user-content-User#event_priority-speaker)

<a name="User#moveToChannel"></a>
### user.moveToChannel(channel)
Moves the user to a channel  

**Params**
- channel <code>Channel</code> | <code>String</code> - Channel name or a channel object


<a name="User#sendMessage"></a>
### user.sendMessage(message)
Sends a message to the user.  

**Params**
- message <code>String</code> - The message to send.


<a name="User#outputStream"></a>
### user.outputStream([noEmptyFrames])
Returns an output stream for listening to the user audio.  

**Params**
- [noEmptyFrames] <code>Boolean</code> - True to cut the output stream during silence. If the output stream
     isn't cut it will keep emitting zero-values when the user isn't
     talking.

**Returns**: <code>MumbleOutputStream</code> - Output stream.  

<a name="User#inputStream"></a>
### user.inputStream()
Returns an input stream for sending audio to the user.  

**Returns**: <code>MumbleInputStream</code> - Input stream.  

<a name="User#canTalk"></a>
### user.canTalk()
Checks whether the user can talk or not.  

**Returns**: <code>Boolean</code> - True if the user can talk.  

<a name="User#canHear"></a>
### user.canHear()
Checks whether the user can hear other people.  

**Returns**: <code>Boolean</code> - True if the user can hear.  

<a name="User#event_disconnect"></a>
### Event: 'disconnect'
Emitted when the user disconnects  


Also available through the client `user-disconnect´ event.

<a name="User#event_mute"></a>
### Event: 'mute'
Emitted when the user is muted or unmuted by the server.  

**Params**
- status <code>Boolean</code> - True when the user is muted, false when unmuted.


Also available through the client `user-mute´ event.

<a name="User#event_self-mute"></a>
### Event: 'self-mute'
Emitted when the user mutes or unmutes themselves.  

**Params**
- status <code>Boolean</code> - True when the user mutes themselves. False when unmuting.


Also available through the client `user-self-mute´ event.

<a name="User#event_self-deaf"></a>
### Event: 'self-deaf'
Emitted when the user deafens or undeafens themselves.  

**Params**
- status <code>Boolean</code> - True when the user deafens themselves. False when undeafening.


Also available through the client `user-self-deaf´ event.

<a name="User#event_suppress"></a>
### Event: 'suppress'
Emitted when the user is suppressed or unsuppressed.  

**Params**
- status <code>Boolean</code> - True when the user is suppressed. False when unsuppressed.


Also available through the client `user-suppress´ event.

<a name="User#event_recording"></a>
### Event: 'recording'
Emitted when the user starts or stops recording.  

**Params**
- status <code>Boolean</code> - True when the user starts recording. False when they stop.


Also available through the client `user-recording´ event.

<a name="User#event_priority-speaker"></a>
### Event: 'priority-speaker'
Emitted when the user gains or loses priority speaker status.  

**Params**
- status <code>Boolean</code> - True when the user gains priority speaker status. False when they lose
     it.


Also available through the client `user-priority-speaker´ event.

