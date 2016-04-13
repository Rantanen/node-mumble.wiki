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
<dt><a href="#applyGain">applyGain(frame, gain)</a></dt>
<dd><p>Applies gain to the audio rame.</p>
</dd>
<dt><a href="#downmixChannels">downmixChannels(frame, channels)</a></dt>
<dd><p>Downmixes multi-channel frame to mono.</p>
</dd>
<dt><a href="#resample">resample(frame, sourceRate, targetRate)</a></dt>
<dd><p>The resampling is done by duplicating samples every now and then so it&#39;s not
the best quality. Also the source/target rate conversion must result in a
whole number of samples for the frame size.</p>
</dd>
<dt><a href="#rescaleToUInt16LE">rescaleToUInt16LE(frame, sourceDepth, sourceUnsigned, sourceBE)</a></dt>
<dd><p>Assuming both source and target Bit depth are multiples of eight, this function rescales the
frame. E.g. it can be used to make a 16 Bit audio frame of an 8 Bit audio frame.</p>
</dd>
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

<a name="applyGain"></a>

## applyGain(frame, gain)
**Params**

- frame <code>Buffer</code> - Audio frame with 16-bit samples.
- gain <code>Number</code> - Multiplier for each sample.


Applies gain to the audio rame.

<a name="downmixChannels"></a>

## downmixChannels(frame, channels)
**Params**

- frame <code>Buffer</code> - Multi-channel audio frame.
- channels <code>Number</code> - Number of channels.


Downmixes multi-channel frame to mono.

<a name="resample"></a>

## resample(frame, sourceRate, targetRate)
Resamples the frame.  

**Params**

- frame <code>Buffer</code> - Original frame
- sourceRate <code>Number</code> - Original sample rate
- targetRate <code>Number</code> - Target sample rate


The resampling is done by duplicating samples every now and then so it's not
the best quality. Also the source/target rate conversion must result in a
whole number of samples for the frame size.

<a name="rescaleToUInt16LE"></a>

## rescaleToUInt16LE(frame, sourceDepth, sourceUnsigned, sourceBE)
Rescales the frame.  

**Params**

- frame <code>Buffer</code> - Original frame
- sourceDepth <code>Number</code> - Original Bit depth
- sourceUnsigned <code>Boolean</code> - whether the source values are unsigned
- sourceBE <code>Boolean</code> - whether the source values are big endian


Assuming both source and target Bit depth are multiples of eight, this function rescales the
frame. E.g. it can be used to make a 16 Bit audio frame of an 8 Bit audio frame.

