## Functions
<dl>
<dt><a href="#MumbleConnection">MumbleConnection(socket)</a></dt>
<dd><p>Mumble connection</p>
</dd>
<dt><a href="#encodeVersion">encodeVersion()</a></dt>
<dd><p>Encodes the version to an uint8 that can be sent to the server for version-exchange</p>
</dd>
</dl>
<a name="MumbleConnection"></a>
## MumbleConnection(socket)
**Params**
- socket - SSL socket connected to the server.


Mumble connection


* [MumbleConnection(socket)](#user-content-MumbleConnection)
  * _Methods_
    * [_dequeueFrames()](#user-content-MumbleConnection#_dequeueFrames)
    * [_findChannel(parentId, name, caseInsensitive)](#user-content-MumbleConnection#_findChannel)
    * [_mix(decoded)](#user-content-MumbleConnection#_mix)
    * [_onChannelState(channelData)](#user-content-MumbleConnection#_onChannelState)
    * [_onCodecVersion(msg)](#user-content-MumbleConnection#_onCodecVersion)
    * [_onPing(msg)](#user-content-MumbleConnection#_onPing)
    * [_onReject(reject)](#user-content-MumbleConnection#_onReject)
    * [_onServerSync(syncData)](#user-content-MumbleConnection#_onServerSync)
    * [_onUDPTunnel(data)](#user-content-MumbleConnection#_onUDPTunnel)
    * [_onUserState(userState)](#user-content-MumbleConnection#_onUserState)
    * [_ping()](#user-content-MumbleConnection#_ping)
    * [_processAudio()](#user-content-MumbleConnection#_processAudio)
    * [_processData(type, data)](#user-content-MumbleConnection#_processData)
    * [_processMessage(type, msg)](#user-content-MumbleConnection#_processMessage)
    * [_waitForPrefix()](#user-content-MumbleConnection#_waitForPrefix)
    * [authenticate(name)](#user-content-MumbleConnection#authenticate)
    * [disconnect()](#user-content-MumbleConnection#disconnect)
    * [initialize()](#user-content-MumbleConnection#initialize)
    * [inputStream(whisperId)](#user-content-MumbleConnection#inputStream)
    * [joinPath(url)](#user-content-MumbleConnection#joinPath)
    * [outputStream(userSession)](#user-content-MumbleConnection#outputStream)
    * [sendEncodedFrame(packet, whisperTarget)](#user-content-MumbleConnection#sendEncodedFrame)
    * [sendMessage(type, data)](#user-content-MumbleConnection#sendMessage)
    * [sendVoice(packet, whisperTarget)](#user-content-MumbleConnection#sendVoice)
    * [sendVoiceFrame(frame, whisperTarget)](#user-content-MumbleConnection#sendVoiceFrame)

<a name="MumbleConnection#_dequeueFrames"></a>
### mumbleConnection._dequeueFrames()

Dequeue the next frames for each user from the Jitterbuffer

<a name="MumbleConnection#_findChannel"></a>
### mumbleConnection._findChannel(parentId, name, caseInsensitive)
**Params**
- parentId - Parent channel ID
- name - Channel name to be looked up
- caseInsensitive - true to perform case insensitive name comparison


Look up a channel by channel name under a parent

<a name="MumbleConnection#_mix"></a>
### mumbleConnection._mix(decoded)
**Params**
- decoded <code>Buffer</code> - Decoded audio sample buffers

**Returns**: <code>Buffer</code> - Mixed audio sample buffer  

Mix a punch of different audio buffers into one

<a name="MumbleConnection#_onChannelState"></a>
### mumbleConnection._onChannelState(channelData)
**Params**
- channelData - Channel state message


Handle channel state message

<a name="MumbleConnection#_onCodecVersion"></a>
### mumbleConnection._onCodecVersion(msg)
**Params**
- msg - Codec message


Handle codecVersion message

<a name="MumbleConnection#_onPing"></a>
### mumbleConnection._onPing(msg)
**Params**
- msg - Ping message


Handle ping message

<a name="MumbleConnection#_onReject"></a>
### mumbleConnection._onReject(reject)
**Params**
- reject - Reject message


Handle the reject message

<a name="MumbleConnection#_onServerSync"></a>
### mumbleConnection._onServerSync(syncData)
**Params**
- syncData - Server sync message


Handle server sync message

<a name="MumbleConnection#_onUDPTunnel"></a>
### mumbleConnection._onUDPTunnel(data)
**Params**
- data - Voice packet


Handle incoming voice data

<a name="MumbleConnection#_onUserState"></a>
### mumbleConnection._onUserState(userState)
**Params**
- userState - User state message


Handle user state message

<a name="MumbleConnection#_ping"></a>
### mumbleConnection._ping()

Send the ping message

<a name="MumbleConnection#_processAudio"></a>
### mumbleConnection._processAudio()

Processes the incoming audio queue

<a name="MumbleConnection#_processData"></a>
### mumbleConnection._processData(type, data)
**Params**
- type - Message type ID
- data - Message data


Process incoming message

<a name="MumbleConnection#_processMessage"></a>
### mumbleConnection._processMessage(type, msg)
**Params**
- type - Message type ID
- msg - Message


Process incoming protobuf message

<a name="MumbleConnection#_waitForPrefix"></a>
### mumbleConnection._waitForPrefix()

Wait for a prefix on the TCP socket

<a name="MumbleConnection#authenticate"></a>
### mumbleConnection.authenticate(name)
**Params**
- name - Username


Authenticate the user

<a name="MumbleConnection#disconnect"></a>
### mumbleConnection.disconnect()

Disconnects the client from Mumble

<a name="MumbleConnection#initialize"></a>
### mumbleConnection.initialize()

Send the static init information

<a name="MumbleConnection#inputStream"></a>
### mumbleConnection.inputStream(whisperId)
**Params**
- whisperId <code>Number</code> - Optional whisper group ID.


Returns a new input stream for audio.

<a name="MumbleConnection#joinPath"></a>
### mumbleConnection.joinPath(url)
**Params**
- url - Mumble URL


Join a channel specified by a Mumble URL

<a name="MumbleConnection#outputStream"></a>
### mumbleConnection.outputStream(userSession)
**Params**
- userSession - int
     Optional user session ID. If omitted the output stream will receive
     the mixed audio output for all users.


Returns a new output stream for audio.

<a name="MumbleConnection#sendEncodedFrame"></a>
### mumbleConnection.sendEncodedFrame(packet, whisperTarget)
**Params**
- packet <code>Buffer</code> - Encoded frame.
- whisperTarget <code>Number</code> - Optional whisper target ID.


Send encoded voice frames.

TODO: Support packet array for multiple frames within one audio packet.

<a name="MumbleConnection#sendMessage"></a>
### mumbleConnection.sendMessage(type, data)
**Params**
- type - Message type ID
- data - Message data


Send a protocol message

<a name="MumbleConnection#sendVoice"></a>
### mumbleConnection.sendVoice(packet, whisperTarget)
**Params**
- packet <code>Buffer</code> - PCM audio data in 16bit unsigned LE format.
- whisperTarget <code>Number</code> - Optional whisper target ID.


Send voice data to the server.

TODO: Add a flush timeout to flush remaining audio data if
      the buffer contains remnant data.

<a name="MumbleConnection#sendVoiceFrame"></a>
### mumbleConnection.sendVoiceFrame(frame, whisperTarget)
**Params**
- frame <code>Buffer</code> - Voice frame.
       The buffer must be the size of a one frame.
       Use sendVoice to send arbitrary length buffers.
- whisperTarget <code>Number</code> - Optional whisper target ID.


Send a voice frame.

<a name="encodeVersion"></a>
## encodeVersion()

Encodes the version to an uint8 that can be sent to the server for version-exchange

