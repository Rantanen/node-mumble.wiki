## Functions
<dl>
<dt><a href="#toVarint">toVarint(Integer)</a> ⇒ <code>Buffer</code></dt>
<dd><p>Converts a number to Mumble varint</p>
</dd>
<dt><a href="#fromVarint">fromVarint(Varint)</a> ⇒ <code>Number</code></dt>
<dd><p>Converts a Mumble varint to an integer</p>
</dd>
<dt><a href="#readPermissions">readPermissions(permissionFlags)</a> ⇒ <code>Object</code></dt>
<dd><p>Read permission flags into an permission object.</p>
</dd>
<dt><a href="#writePermissions">writePermissions(permissionObject)</a> ⇒ <code>Number</code></dt>
<dd><p>Read permission flags into an permission object.</p>
</dd>
</dl>
<a name="toVarint"></a>
## toVarint(Integer)
**Params**
- Integer <code>Number</code> - to convert

**Returns**: <code>Buffer</code> - Varint encoded number  

Converts a number to Mumble varint

<a name="fromVarint"></a>
## fromVarint(Varint)
**Params**
- Varint <code>Buffer</code> - to convert

**Returns**: <code>Number</code> - Decoded integer  

Converts a Mumble varint to an integer

<a name="readPermissions"></a>
## readPermissions(permissionFlags)
**Params**
- permissionFlags <code>Number</code> - Permission bit flags

**Returns**: <code>Object</code> - Permission object with the bit flags decoded.  

Read permission flags into an permission object.

<a name="writePermissions"></a>
## writePermissions(permissionObject)
**Params**
- permissionObject <code>Object</code> - Permissions object

**Returns**: <code>Number</code> - Permission bit flags  

Read permission flags into an permission object.

