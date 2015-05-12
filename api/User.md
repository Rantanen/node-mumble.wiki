<a name="User"></a>
## User()

Single user on the server.


* [User()](#user-content-User)
  * [moveToChannel(channel)](#user-content-User#moveToChannel)
  * [sendMessage(message)](#user-content-User#sendMessage)
  * [outputStream([noEmptyFrames])](#user-content-User#outputStream)
  * [inputStream()](#user-content-User#inputStream)
  * [canTalk()](#user-content-User#canTalk)
  * [canHear()](#user-content-User#canHear)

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

