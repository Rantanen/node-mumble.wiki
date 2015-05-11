<a name="MumbleOutputStream"></a>
## MumbleOutputStream
**Kind**: global class  
**this**: <code>{MumbleOutputStream}</code>  

* [MumbleOutputStream](#MumbleOutputStream)
  * [new MumbleOutputStream(connection)](#new_MumbleOutputStream_new)
  * [.close()](#MumbleOutputStream#close)
  * [._addAudio(session, sequence, audioFrame)](#MumbleOutputStream#_addAudio)
  * [._read(size)](#MumbleOutputStream#_read)

<a name="new_MumbleOutputStream_new"></a>
### new MumbleOutputStream(connection)
Mumble output stream


| Param | Type | Description |
| --- | --- | --- |
| connection | <code>MumbleConnection</code> | Mumble connection to read from |

<a name="MumbleOutputStream#close"></a>
### mumbleOutputStream.close()
Closes the stream

**Kind**: instance method of <code>[MumbleOutputStream](#MumbleOutputStream)</code>  
<a name="MumbleOutputStream#_addAudio"></a>
### mumbleOutputStream._addAudio(session, sequence, audioFrame)
Adds audio frames to the buffer

This method is used internally

**Kind**: instance method of <code>[MumbleOutputStream](#MumbleOutputStream)</code>  

| Param | Type | Description |
| --- | --- | --- |
| session | <code>Number</code> | User session ID |
| sequence | <code>Number</code> | Frame sequence number |
| audioFrame | <code>Buffer</code> | Frame voice data buffer |

<a name="MumbleOutputStream#_read"></a>
### mumbleOutputStream._read(size)
ReadableStream _read implementation

This method is called by the ReadableStream when it requests more data.

**Kind**: instance method of <code>[MumbleOutputStream](#MumbleOutputStream)</code>  

| Param | Type | Description |
| --- | --- | --- |
| size | <code>Number</code> | Number of bytes to read |

