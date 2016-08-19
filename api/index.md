<a name="connect"></a>

## connect(url, [options], done)
Connect to the Mumble server.  

**Params**

- url <code>string</code> - Mumble server address.
- [options] <code>Object</code> - TLS options.
- done <code>function</code> - Connection callback receiving [MumbleClient](MumbleClient).

**Returns**: <code>ConnectionManager</code> - The manager used to establish the connection.  

The URL specifies the Mumble server address. It can be either host with
optional port specified with `host:port` or then the full `mumble://`.

