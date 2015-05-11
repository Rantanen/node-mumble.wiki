<a name="MumbleInputStream"></a>
## MumbleInputStream
**Kind**: global class  
**this**: <code>{MumbleInputStream}</code>  

* [MumbleInputStream](#MumbleInputStream)
  * [new MumbleInputStream(connection)](#new_MumbleInputStream_new)
  * [.close()](#MumbleInputStream#close)
  * [._processBuffer()](#MumbleInputStream#_processBuffer)
  * [._write(chunk, encoding, callback)](#MumbleInputStream#_write)

<a name="new_MumbleInputStream_new"></a>
### new MumbleInputStream(connection)
Mumble input stream


| Param | Type | Description |
| --- | --- | --- |
| connection | <code>MumbleConnection</code> | Mumble connection to write to |

<a name="MumbleInputStream#close"></a>
### mumbleInputStream.close()
Closes the stream

**Kind**: instance method of <code>[MumbleInputStream](#MumbleInputStream)</code>  
<a name="MumbleInputStream#_processBuffer"></a>
### mumbleInputStream._processBuffer()
Processes the frameQueue by sending frames to the connection

**Kind**: instance method of <code>[MumbleInputStream](#MumbleInputStream)</code>  
<a name="MumbleInputStream#_write"></a>
### mumbleInputStream._write(chunk, encoding, callback)
Writes incoming chunks to the voice channel

This method is called by the WritableStream when data is being written.

**Kind**: instance method of <code>[MumbleInputStream](#MumbleInputStream)</code>  

| Param | Type | Description |
| --- | --- | --- |
| chunk | <code>Buffer</code> | The chunk to be written |
| encoding | <code>String</code> | Not used |
| callback | <code>function</code> | Callback to signal writing the chunk is done. |

