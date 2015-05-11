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
## toVarint(Integer) ⇒ <code>Buffer</code>
Converts a number to Mumble varint

**Kind**: global function  
**Returns**: <code>Buffer</code> - Varint encoded number  

| Param | Type | Description |
| --- | --- | --- |
| Integer | <code>Number</code> | to convert |

<a name="fromVarint"></a>
## fromVarint(Varint) ⇒ <code>Number</code>
Converts a Mumble varint to an integer

**Kind**: global function  
**Returns**: <code>Number</code> - Decoded integer  

| Param | Type | Description |
| --- | --- | --- |
| Varint | <code>Buffer</code> | to convert |

<a name="readPermissions"></a>
## readPermissions(permissionFlags) ⇒ <code>Object</code>
Read permission flags into an permission object.

**Kind**: global function  
**Returns**: <code>Object</code> - Permission object with the bit flags decoded.  

| Param | Type | Description |
| --- | --- | --- |
| permissionFlags | <code>Number</code> | Permission bit flags |

<a name="writePermissions"></a>
## writePermissions(permissionObject) ⇒ <code>Number</code>
Read permission flags into an permission object.

**Kind**: global function  
**Returns**: <code>Number</code> - Permission bit flags  

| Param | Type | Description |
| --- | --- | --- |
| permissionObject | <code>Object</code> | Permissions object |

