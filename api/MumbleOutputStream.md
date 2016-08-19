<a name="MumbleOutputStream"></a>

## MumbleOutputStream
Output stream for streaming audio out of Mumble.  

**this**: <code>{MumbleOutputStream}</code>  


* [MumbleOutputStream](#user-content-MumbleOutputStream)
  * _Methods_
    * [_read(size)](#user-content-MumbleOutputStream+_read)
    * [close()](#user-content-MumbleOutputStream+close)

<a name="new_MumbleOutputStream_new"></a>

### new MumbleOutputStream(connection, sessionId, options)
**Params**

- connection <code>MumbleConnection</code> - Mumble connection to read from.
- sessionId <code>number</code> - User session ID.
- options <code>Object</code> - Stream options.


The stream implements the `ReadableStream` interface

The output data will be 16-bit PCM at 48 kHz. There's no options to resample
it like there are for the InputStream.

<a name="MumbleOutputStream+_read"></a>

### mumbleOutputStream._read(size)
**Params**

- size <code>number</code> - Number of bytes to read


ReadableStream _read implementation

This method is called by the ReadableStream when it requests more data.

<a name="MumbleOutputStream+close"></a>

### mumbleOutputStream.close()
Closes the stream  


