<a name="MumbleInputStream"></a>
## MumbleInputStream
**this**: <code>{MumbleInputStream}</code>  


* [MumbleInputStream](#user-content-MumbleInputStream)
  * [new MumbleInputStream(connection)](#user-content-new_MumbleInputStream_new)
  * [close()](#user-content-MumbleInputStream#close)
  * [_processBuffer()](#user-content-MumbleInputStream#_processBuffer)
  * [_write(chunk, encoding, callback)](#user-content-MumbleInputStream#_write)

<a name="new_MumbleInputStream_new"></a>
### new MumbleInputStream(connection)
**Params**
- connection <code>MumbleConnection</code> - Mumble connection to write to


Mumble input stream

<a name="MumbleInputStream#close"></a>
### mumbleInputStream.close()

Closes the stream

<a name="MumbleInputStream#_processBuffer"></a>
### mumbleInputStream._processBuffer()

Processes the frameQueue by sending frames to the connection

<a name="MumbleInputStream#_write"></a>
### mumbleInputStream._write(chunk, encoding, callback)
**Params**
- chunk <code>Buffer</code> - The chunk to be written
- encoding <code>String</code> - Not used
- callback <code>function</code> - Callback to signal writing the chunk is done.


Writes incoming chunks to the voice channel

This method is called by the WritableStream when data is being written.

