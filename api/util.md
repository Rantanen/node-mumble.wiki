## Functions
<dl>
<dt><a href="#toVarint">toVarint(Integer)</a> ⇒ <code>Buffer</code></dt>
<dd></dd>
<dt><a href="#fromVarint">fromVarint(Varint)</a> ⇒ <code>Number</code></dt>
<dd></dd>
<dt><a href="#readPermissions">readPermissions(permissionFlags)</a> ⇒ <code>Object</code></dt>
<dd></dd>
<dt><a href="#writePermissions">writePermissions(permissionObject)</a> ⇒ <code>Number</code></dt>
<dd></dd>
</dl>
<a name="toVarint"></a>
## toVarint(Integer)
Converts a number to Mumble varint  

**See**: [http://mumble-protocol.readthedocs.org/en/latest/voice_data.html#variable-length-integer-encoding](http://mumble-protocol.readthedocs.org/en/latest/voice_data.html#variable-length-integer-encoding)  
**Params**
- Integer <code>Number</code> - to convert

**Returns**: <code>Buffer</code> - Varint encoded number  

<a name="fromVarint"></a>
## fromVarint(Varint)
Converts a Mumble varint to an integer  

**See**: [http://mumble-protocol.readthedocs.org/en/latest/voice_data.html#variable-length-integer-encoding](http://mumble-protocol.readthedocs.org/en/latest/voice_data.html#variable-length-integer-encoding)  
**Params**
- Varint <code>Buffer</code> - to convert

**Returns**: <code>Number</code> - Decoded integer  

<a name="readPermissions"></a>
## readPermissions(permissionFlags)
Read permission flags into an permission object.  

**Params**
- permissionFlags <code>Number</code> - Permission bit flags

**Returns**: <code>Object</code> - Permission object with the bit flags decoded.  

<a name="writePermissions"></a>
## writePermissions(permissionObject)
Write permission flags into an permission object.  

**Params**
- permissionObject <code>Object</code> - Permissions object

**Returns**: <code>Number</code> - Permission bit flags  

