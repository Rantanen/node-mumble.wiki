<a name="MumbleOutputStream"></a>
## MumbleOutputStream
**this**: <code>{MumbleOutputStream}</code>  


* [MumbleOutputStream](#user-content-MumbleOutputStream)
  * [new MumbleOutputStream(connection)](#user-content-new_MumbleOutputStream_new)
  * [close()](#user-content-MumbleOutputStream#close)
  * [_addAudio(session, sequence, audioFrame)](#user-content-MumbleOutputStream#_addAudio)
  * [_read(size)](#user-content-MumbleOutputStream#_read)

<a name="new_MumbleOutputStream_new"></a>
### new MumbleOutputStream(connection)
**Params**
- connection <code>MumbleConnection</code> - Mumble connection to read from


Mumble output stream

<a name="MumbleOutputStream#close"></a>
### mumbleOutputStream.close()

Closes the stream

<a name="MumbleOutputStream#_addAudio"></a>
### mumbleOutputStream._addAudio(session, sequence, audioFrame)
**Params**
- session <code>Number</code> - User session ID
- sequence <code>Number</code> - Frame sequence number
- audioFrame <code>Buffer</code> - Frame voice data buffer


Adds audio frames to the buffer

This method is used internally

<a name="MumbleOutputStream#_read"></a>
### mumbleOutputStream._read(size)
**Params**
- size <code>Number</code> - Number of bytes to read


ReadableStream _read implementation

This method is called by the ReadableStream when it requests more data.

