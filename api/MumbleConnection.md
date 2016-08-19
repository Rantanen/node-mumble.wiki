## Functions

<dl>
<dt><a href="#MumbleConnection">MumbleConnection(socket, options)</a></dt>
<dd><p>Mumble connection</p>
</dd>
<dt><a href="#encodeVersion">encodeVersion(major, minor, patch)</a> ⇒ <code>number</code></dt>
<dd><p>Encodes the version to an uint8 that can be sent to the server for version-exchange</p>
</dd>
</dl>

<a name="MumbleConnection"></a>

## MumbleConnection(socket, options)
**Params**

- socket <code>Socket</code> - SSL socket connected to the server.
- options <code>Object</code> - Connection options.


Mumble connection


* [MumbleConnection(socket, options)](#user-content-MumbleConnection)
  * _Methods_
    * [authenticate(name, password, tokens)](#user-content-MumbleConnection+authenticate)
    * [disconnect()](#user-content-MumbleConnection+disconnect)
    * [initialize()](#user-content-MumbleConnection+initialize)
    * [inputStream(options)](#user-content-MumbleConnection+inputStream)
    * [joinPath(path)](#user-content-MumbleConnection+joinPath)
    * [outputStream(userSession, noEmptyFrames)](#user-content-MumbleConnection+outputStream)
    * [sendEncodedFrame(packets, codec, [whisperTarget], [voiceSequence])](#user-content-MumbleConnection+sendEncodedFrame)
    * [sendMessage(type, data)](#user-content-MumbleConnection+sendMessage)
    * [sendVoice(chunk, whisperTarget)](#user-content-MumbleConnection+sendVoice)
    * [sendVoiceFrame(frame, [whisperTarget], [voiceSequence])](#user-content-MumbleConnection+sendVoiceFrame)

<a name="MumbleConnection+authenticate"></a>

### mumbleConnection.authenticate(name, password, tokens)
**Params**

- name <code>string</code> - Username
- password <code>string</code> - User password
- tokens <code>Array.&lt;string&gt;</code> - Access tokens


Authenticate the user

<a name="MumbleConnection+disconnect"></a>

### mumbleConnection.disconnect()

Disconnects the client from Mumble

<a name="MumbleConnection+initialize"></a>

### mumbleConnection.initialize()

Send the static init information

<a name="MumbleConnection+inputStream"></a>

### mumbleConnection.inputStream(options)
**Params**

- options <code>Object</code> - Input stream options

**Returns**: <code>MumbleInputStream</code> - Input stream.  

Returns a new input stream for audio.

<a name="MumbleConnection+joinPath"></a>

### mumbleConnection.joinPath(path)
**Params**

- path <code>string</code> - Path to join.


Join a channel specified by a Mumble URL

<a name="MumbleConnection+outputStream"></a>

### mumbleConnection.outputStream(userSession, noEmptyFrames)
**Params**

- userSession <code>number</code> - Optional user session ID. If omitted the output stream will receive
     the mixed audio output for all users.
- noEmptyFrames <code>bool</code> - Enable or disable emitting empty frames for silence.

**Returns**: <code>MumbleOutputStream</code> - Output stream.  

Returns a new output stream for audio.

<a name="MumbleConnection+sendEncodedFrame"></a>

### mumbleConnection.sendEncodedFrame(packets, codec, [whisperTarget], [voiceSequence])
Send encoded voice frames.  

**Params**

- packets <code>Buffer</code> - Encoded frames.
- codec <code>number</code> - Audio codec number for the packets.
- [whisperTarget] <code>number</code> - Optional whisper target ID. Defaults to null.
- [voiceSequence] <code>number</code> - Voice packet sequence number. Required when multiplexing several audio
     streams to different users.

**Returns**: <code>number</code> - Amount of frames sent.  

<a name="MumbleConnection+sendMessage"></a>

### mumbleConnection.sendMessage(type, data)
**Params**

- type <code>string</code> - Message type ID
- data <code>Object</code> - Message data


Send a protocol message

<a name="MumbleConnection+sendVoice"></a>

### mumbleConnection.sendVoice(chunk, whisperTarget)
**Params**

- chunk <code>Buffer</code> - PCM audio data in 16bit unsigned LE format.
- whisperTarget <code>number</code> - Optional whisper target ID.


Send voice data to the server.

TODO: Add a flush timeout to flush remaining audio data if
      the buffer contains remnant data.

<a name="MumbleConnection+sendVoiceFrame"></a>

### mumbleConnection.sendVoiceFrame(frame, [whisperTarget], [voiceSequence])
Send a voice frame.  

**Params**

- frame <code>Buffer</code> - Voice frame.
     The buffer must be the size of a one frame.
     Use sendVoice to send arbitrary length buffers.
- [whisperTarget] <code>number</code> - Optional whisper target ID. Defaults to null.
- [voiceSequence] <code>number</code> - Voice packet sequence number. Required when multiplexing several audio
     streams to different users.

**Returns**: <code>Buffer</code> - Frames sent  

<a name="encodeVersion"></a>

## encodeVersion(major, minor, patch)
**Params**

- major <code>number</code> - Major version.
- minor <code>number</code> - Minor version.
- patch <code>number</code> - Patch number.

**Returns**: <code>number</code> - 32-bit encoded version number.  

Encodes the version to an uint8 that can be sent to the server for version-exchange

