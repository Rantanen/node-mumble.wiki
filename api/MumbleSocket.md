<a name="MumbleSocket"></a>
## MumbleSocket
**Kind**: global class  
**this**: <code>{MumbleSocket}</code>  

* [MumbleSocket](#MumbleSocket)
  * [new MumbleSocket(socket)](#new_MumbleSocket_new)
  * [.receiveData(data)](#MumbleSocket#receiveData)
  * [.read(length, callback)](#MumbleSocket#read)
  * [.write(buffer)](#MumbleSocket#write)
  * [.end()](#MumbleSocket#end)

<a name="new_MumbleSocket_new"></a>
### new MumbleSocket(socket)
Mumble network protocol wrapper for an SSL socket


| Param | Type | Description |
| --- | --- | --- |
| socket | <code>Socket</code> | SSL socket to be wrapped.     The socket must be connected to the Mumble server. |

<a name="MumbleSocket#receiveData"></a>
### mumbleSocket.receiveData(data)
Handle incoming data from the socket

**Kind**: instance method of <code>[MumbleSocket](#MumbleSocket)</code>  

| Param | Type | Description |
| --- | --- | --- |
| data | <code>Buffer</code> | Incoming data buffer |

<a name="MumbleSocket#read"></a>
### mumbleSocket.read(length, callback)
Queue a reader callback for incoming data.

**Kind**: instance method of <code>[MumbleSocket](#MumbleSocket)</code>  

| Param | Type | Description |
| --- | --- | --- |
| length | <code>number</code> | The amount of data this callback expects |
| callback | <code>function</code> | The data callback |

<a name="MumbleSocket#write"></a>
### mumbleSocket.write(buffer)
Write message into the socket

**Kind**: instance method of <code>[MumbleSocket](#MumbleSocket)</code>  

| Param | Type | Description |
| --- | --- | --- |
| buffer | <code>Buffer</code> | Message to write |

<a name="MumbleSocket#end"></a>
### mumbleSocket.end()
Close the socket

**Kind**: instance method of <code>[MumbleSocket](#MumbleSocket)</code>  
