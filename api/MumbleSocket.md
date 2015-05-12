<a name="MumbleSocket"></a>
## MumbleSocket
**this**: <code>{MumbleSocket}</code>  


* [MumbleSocket](#user-content-MumbleSocket)
  * [new MumbleSocket(socket)](#user-content-new_MumbleSocket_new)
  * [receiveData(data)](#user-content-MumbleSocket#receiveData)
  * [read(length, callback)](#user-content-MumbleSocket#read)
  * [write(buffer)](#user-content-MumbleSocket#write)
  * [end()](#user-content-MumbleSocket#end)

<a name="new_MumbleSocket_new"></a>
### new MumbleSocket(socket)
**Params**
- socket <code>Socket</code> - SSL socket to be wrapped.
    The socket must be connected to the Mumble server.


Mumble network protocol wrapper for an SSL socket

<a name="MumbleSocket#receiveData"></a>
### mumbleSocket.receiveData(data)
**Params**
- data <code>Buffer</code> - Incoming data buffer


Handle incoming data from the socket

<a name="MumbleSocket#read"></a>
### mumbleSocket.read(length, callback)
**Params**
- length <code>number</code> - The amount of data this callback expects
- callback <code>function</code> - The data callback


Queue a reader callback for incoming data.

<a name="MumbleSocket#write"></a>
### mumbleSocket.write(buffer)
**Params**
- buffer <code>Buffer</code> - Message to write


Write message into the socket

<a name="MumbleSocket#end"></a>
### mumbleSocket.end()

Close the socket

