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
Mumble connection

**Kind**: global function  

| Param | Description |
| --- | --- |
| socket | SSL socket connected to the server. |


* [MumbleConnection(socket)](#MumbleConnection)
  * [.initialize()](#MumbleConnection#initialize)
  * [.authenticate(name)](#MumbleConnection#authenticate)
  * [.sendMessage(type, data)](#MumbleConnection#sendMessage)
  * [.outputStream(userSession)](#MumbleConnection#outputStream)
  * [.inputStream(whisperId)](#MumbleConnection#inputStream)
  * [.joinPath(url)](#MumbleConnection#joinPath)
  * [.sendVoice(packet, whisperTarget)](#MumbleConnection#sendVoice)
  * [.sendVoiceFrame(frame, whisperTarget)](#MumbleConnection#sendVoiceFrame)
  * [.sendEncodedFrame(packet, whisperTarget)](#MumbleConnection#sendEncodedFrame)
  * [.disconnect()](#MumbleConnection#disconnect)
  * [._processData(type, data)](#MumbleConnection#_processData)
  * [._processMessage(type, msg)](#MumbleConnection#_processMessage)
  * [._onCodecVersion(msg)](#MumbleConnection#_onCodecVersion)
  * [._onPing(msg)](#MumbleConnection#_onPing)
  * [._onChannelState(channelData)](#MumbleConnection#_onChannelState)
  * [._onUserState(userState)](#MumbleConnection#_onUserState)
  * [._onServerSync(syncData)](#MumbleConnection#_onServerSync)
  * [._onReject(reject)](#MumbleConnection#_onReject)
  * [._onUDPTunnel(data)](#MumbleConnection#_onUDPTunnel)
  * [._processAudio()](#MumbleConnection#_processAudio)
  * [._dequeueFrames()](#MumbleConnection#_dequeueFrames)
  * [._mix(decoded)](#MumbleConnection#_mix) ⇒ <code>Buffer</code>
  * [._waitForPrefix()](#MumbleConnection#_waitForPrefix)
  * [._ping()](#MumbleConnection#_ping)
  * [._findChannel(parentId, name, caseInsensitive)](#MumbleConnection#_findChannel)

<a name="MumbleConnection#initialize"></a>
### mumbleConnection.initialize()
Send the static init information

**Kind**: instance method of <code>[MumbleConnection](#MumbleConnection)</code>  
<a name="MumbleConnection#authenticate"></a>
### mumbleConnection.authenticate(name)
Authenticate the user

**Kind**: instance method of <code>[MumbleConnection](#MumbleConnection)</code>  

| Param | Description |
| --- | --- |
| name | Username |

<a name="MumbleConnection#sendMessage"></a>
### mumbleConnection.sendMessage(type, data)
Send a protocol message

**Kind**: instance method of <code>[MumbleConnection](#MumbleConnection)</code>  

| Param | Description |
| --- | --- |
| type | Message type ID |
| data | Message data |

<a name="MumbleConnection#outputStream"></a>
### mumbleConnection.outputStream(userSession)
Returns a new output stream for audio.

**Kind**: instance method of <code>[MumbleConnection](#MumbleConnection)</code>  

| Param | Description |
| --- | --- |
| userSession | int      Optional user session ID. If omitted the output stream will receive      the mixed audio output for all users. |

<a name="MumbleConnection#inputStream"></a>
### mumbleConnection.inputStream(whisperId)
Returns a new input stream for audio.

**Kind**: instance method of <code>[MumbleConnection](#MumbleConnection)</code>  

| Param | Type | Description |
| --- | --- | --- |
| whisperId | <code>Number</code> | Optional whisper group ID. |

<a name="MumbleConnection#joinPath"></a>
### mumbleConnection.joinPath(url)
Join a channel specified by a Mumble URL

**Kind**: instance method of <code>[MumbleConnection](#MumbleConnection)</code>  

| Param | Description |
| --- | --- |
| url | Mumble URL |

<a name="MumbleConnection#sendVoice"></a>
### mumbleConnection.sendVoice(packet, whisperTarget)
Send voice data to the server.

TODO: Add a flush timeout to flush remaining audio data if
      the buffer contains remnant data.

**Kind**: instance method of <code>[MumbleConnection](#MumbleConnection)</code>  

| Param | Type | Description |
| --- | --- | --- |
| packet | <code>Buffer</code> | PCM audio data in 16bit unsigned LE format. |
| whisperTarget | <code>Number</code> | Optional whisper target ID. |

<a name="MumbleConnection#sendVoiceFrame"></a>
### mumbleConnection.sendVoiceFrame(frame, whisperTarget)
Send a voice frame.

**Kind**: instance method of <code>[MumbleConnection](#MumbleConnection)</code>  

| Param | Type | Description |
| --- | --- | --- |
| frame | <code>Buffer</code> | Voice frame.        The buffer must be the size of a one frame.        Use sendVoice to send arbitrary length buffers. |
| whisperTarget | <code>Number</code> | Optional whisper target ID. |

<a name="MumbleConnection#sendEncodedFrame"></a>
### mumbleConnection.sendEncodedFrame(packet, whisperTarget)
Send encoded voice frames.

TODO: Support packet array for multiple frames within one audio packet.

**Kind**: instance method of <code>[MumbleConnection](#MumbleConnection)</code>  

| Param | Type | Description |
| --- | --- | --- |
| packet | <code>Buffer</code> | Encoded frame. |
| whisperTarget | <code>Number</code> | Optional whisper target ID. |

<a name="MumbleConnection#disconnect"></a>
### mumbleConnection.disconnect()
Disconnects the client from Mumble

**Kind**: instance method of <code>[MumbleConnection](#MumbleConnection)</code>  
<a name="MumbleConnection#_processData"></a>
### mumbleConnection._processData(type, data)
Process incoming message

**Kind**: instance method of <code>[MumbleConnection](#MumbleConnection)</code>  

| Param | Description |
| --- | --- |
| type | Message type ID |
| data | Message data |

<a name="MumbleConnection#_processMessage"></a>
### mumbleConnection._processMessage(type, msg)
Process incoming protobuf message

**Kind**: instance method of <code>[MumbleConnection](#MumbleConnection)</code>  

| Param | Description |
| --- | --- |
| type | Message type ID |
| msg | Message |

<a name="MumbleConnection#_onCodecVersion"></a>
### mumbleConnection._onCodecVersion(msg)
Handle codecVersion message

**Kind**: instance method of <code>[MumbleConnection](#MumbleConnection)</code>  

| Param | Description |
| --- | --- |
| msg | Codec message |

<a name="MumbleConnection#_onPing"></a>
### mumbleConnection._onPing(msg)
Handle ping message

**Kind**: instance method of <code>[MumbleConnection](#MumbleConnection)</code>  

| Param | Description |
| --- | --- |
| msg | Ping message |

<a name="MumbleConnection#_onChannelState"></a>
### mumbleConnection._onChannelState(channelData)
Handle channel state message

**Kind**: instance method of <code>[MumbleConnection](#MumbleConnection)</code>  

| Param | Description |
| --- | --- |
| channelData | Channel state message |

<a name="MumbleConnection#_onUserState"></a>
### mumbleConnection._onUserState(userState)
Handle user state message

**Kind**: instance method of <code>[MumbleConnection](#MumbleConnection)</code>  

| Param | Description |
| --- | --- |
| userState | User state message |

<a name="MumbleConnection#_onServerSync"></a>
### mumbleConnection._onServerSync(syncData)
Handle server sync message

**Kind**: instance method of <code>[MumbleConnection](#MumbleConnection)</code>  

| Param | Description |
| --- | --- |
| syncData | Server sync message |

<a name="MumbleConnection#_onReject"></a>
### mumbleConnection._onReject(reject)
Handle the reject message

**Kind**: instance method of <code>[MumbleConnection](#MumbleConnection)</code>  

| Param | Description |
| --- | --- |
| reject | Reject message |

<a name="MumbleConnection#_onUDPTunnel"></a>
### mumbleConnection._onUDPTunnel(data)
Handle incoming voice data

**Kind**: instance method of <code>[MumbleConnection](#MumbleConnection)</code>  

| Param | Description |
| --- | --- |
| data | Voice packet |

<a name="MumbleConnection#_processAudio"></a>
### mumbleConnection._processAudio()
Processes the incoming audio queue

**Kind**: instance method of <code>[MumbleConnection](#MumbleConnection)</code>  
<a name="MumbleConnection#_dequeueFrames"></a>
### mumbleConnection._dequeueFrames()
Dequeue the next frames for each user from the Jitterbuffer

**Kind**: instance method of <code>[MumbleConnection](#MumbleConnection)</code>  
<a name="MumbleConnection#_mix"></a>
### mumbleConnection._mix(decoded) ⇒ <code>Buffer</code>
Mix a punch of different audio buffers into one

**Kind**: instance method of <code>[MumbleConnection](#MumbleConnection)</code>  
**Returns**: <code>Buffer</code> - Mixed audio sample buffer  

| Param | Type | Description |
| --- | --- | --- |
| decoded | <code>Buffer</code> | Decoded audio sample buffers |

<a name="MumbleConnection#_waitForPrefix"></a>
### mumbleConnection._waitForPrefix()
Wait for a prefix on the TCP socket

**Kind**: instance method of <code>[MumbleConnection](#MumbleConnection)</code>  
<a name="MumbleConnection#_ping"></a>
### mumbleConnection._ping()
Send the ping message

**Kind**: instance method of <code>[MumbleConnection](#MumbleConnection)</code>  
<a name="MumbleConnection#_findChannel"></a>
### mumbleConnection._findChannel(parentId, name, caseInsensitive)
Look up a channel by channel name under a parent

**Kind**: instance method of <code>[MumbleConnection](#MumbleConnection)</code>  

| Param | Description |
| --- | --- |
| parentId | Parent channel ID |
| name | Channel name to be looked up |
| caseInsensitive | true to perform case insensitive name comparison |

<a name="encodeVersion"></a>
## encodeVersion()
Encodes the version to an uint8 that can be sent to the server for version-exchange

**Kind**: global function  
