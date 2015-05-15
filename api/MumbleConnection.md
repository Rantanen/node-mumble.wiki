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
    * [_onServerSync(syncData)](#user-content-MumbleConnection#_onServerSync)
    * [authenticate(name)](#user-content-MumbleConnection#authenticate)
    * [disconnect()](#user-content-MumbleConnection#disconnect)
    * [initialize()](#user-content-MumbleConnection#initialize)
    * [inputStream(options)](#user-content-MumbleConnection#inputStream)
    * [joinPath(url)](#user-content-MumbleConnection#joinPath)
    * [outputStream(userSession)](#user-content-MumbleConnection#outputStream)
    * [sendEncodedFrame(packet, codec, [whisperTarget], [voiceSequence])](#user-content-MumbleConnection#sendEncodedFrame)
    * [sendMessage(type, data)](#user-content-MumbleConnection#sendMessage)
    * [sendVoice(packet, whisperTarget)](#user-content-MumbleConnection#sendVoice)
    * [sendVoiceFrame(frame, [whisperTarget], [voiceSequence])](#user-content-MumbleConnection#sendVoiceFrame)

<a name="MumbleConnection#_onServerSync"></a>
### mumbleConnection._onServerSync(syncData)
**Params**
- syncData - Server sync message


Handle server sync message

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
### mumbleConnection.inputStream(options)
**Params**
- options <code>Object</code> - Input stream options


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
### mumbleConnection.sendEncodedFrame(packet, codec, [whisperTarget], [voiceSequence])
Send encoded voice frames.  

**Params**
- packet <code>Buffer</code> - Encoded frame.
- codec <code>Number</code> - Audio codec number for the packets.
- [whisperTarget] <code>Number</code> - Optional whisper target ID. Defaults to null.
- [voiceSequence] <code>Number</code> - Voice packet sequence number. Required when multiplexing several audio
     streams to different users.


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
### mumbleConnection.sendVoiceFrame(frame, [whisperTarget], [voiceSequence])
Send a voice frame.  

**Params**
- frame <code>Buffer</code> - Voice frame.
     The buffer must be the size of a one frame.
     Use sendVoice to send arbitrary length buffers.
- [whisperTarget] <code>Number</code> - Optional whisper target ID. Defaults to null.
- [voiceSequence] <code>Number</code> - Voice packet sequence number. Required when multiplexing several audio
     streams to different users.


<a name="encodeVersion"></a>
## encodeVersion()

Encodes the version to an uint8 that can be sent to the server for version-exchange

