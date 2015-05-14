<a name="connect"></a>
## connect(url, options, done)
Connect to the Mumble server.  

**Params**
- url <code>String</code> - Mumble server address.
- options <code>Object</code> - TLS options.
- done <code>function</code> - Connection callback receiving [MumbleClient](MumbleClient).


The URL specifies the Mumble server address. It can be either host with
optional port specified with `host:port` or then the full `mumble://`.

