<a name="MumbleConnectionManager"></a>

## MumbleConnectionManager
Mumble connection manager  



* [MumbleConnectionManager](#user-content-MumbleConnectionManager)
  * _Methods_
    * [connect(done)](#user-content-MumbleConnectionManager+connect)

<a name="new_MumbleConnectionManager_new"></a>

### new MumbleConnectionManager(url, options)
**Params**

- url <code>string</code> - Mumble server address.
- options <code>Object</code> - TLS options.


A connection tool to decouple connecting to the server
from the module itself.

The URL specified to the connection manager the Mumble server address.
It can be either host with optional port specified with `host:port`
or then the full `mumble://`.

<a name="MumbleConnectionManager+connect"></a>

### mumbleConnectionManager.connect(done)
Connect to the Mumble server.  

**Params**

- done <code>function</code> - Connection callback receiving [MumbleClient](MumbleClient).


Connects to the Mumble server provided in the constructor

