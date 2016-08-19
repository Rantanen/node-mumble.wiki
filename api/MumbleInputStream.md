<a name="MumbleInputStream"></a>

## MumbleInputStream
Input stream for sending audio to Mumble.  

**this**: <code>{MumbleInputStream}</code>  


* [MumbleInputStream](#user-content-MumbleInputStream)
  * _Methods_
    * [close()](#user-content-MumbleInputStream+close)
    * [setGain(gain)](#user-content-MumbleInputStream+setGain)

<a name="new_MumbleInputStream_new"></a>

### new MumbleInputStream(connection, options)
**Params**

- connection <code>MumbleConnection</code> - Mumble connection to write to
- options <code>Object</code> - Stream options.
    - .sampleRate <code>number</code> - Input sample rate. Defaults to 48000.
    - .channels <code>number</code> - Input channels. Defaults to 1.
    - .gain <code>number</code> - Volume multiplier. Defaults to 1.


The stream implements the `WritableStream` interface.

The input data format can be specified with the constructor options. The
final audio will be converted to mono 16-bit PCM at 48 kHz.

Currently the packets are sent to murmur in 10ms packets. The sample rate
should be such that it can divide the audio to packets of that size.

<a name="MumbleInputStream+close"></a>

### mumbleInputStream.close()
Closes the stream  


<a name="MumbleInputStream+setGain"></a>

### mumbleInputStream.setGain(gain)
Change the volume multiplier  

**Params**

- gain <code>number</code> - New gain value.


