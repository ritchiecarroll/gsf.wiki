# WaveFormatChunk.AudioFormat Property 
 

Gets or sets audio format used by the <a href="T_GSF_Media_WaveFile">WaveFile</a>.

**Namespace:**&nbsp;<a href="N_GSF_Media">GSF.Media</a><br />**Assembly:**&nbsp;GSF.Media (in GSF.Media.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">ushort</a> AudioFormat { get; set; }
```

**VB**<br />
``` VB
Public Property AudioFormat As <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">UShort</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
property <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">unsigned short</a> AudioFormat {
	<a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">unsigned short</a> get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">unsigned short</a> value);
}
```

**F#**<br />
``` F#
member AudioFormat : <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">uint16</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_AudioFormat();
function set_AudioFormat(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">UInt16</a>

## Remarks
PCM = 1 (i.e., linear quantization), values other than 1 typically indicate some form of compression. See <a href="T_GSF_Media_WaveFormat">WaveFormat</a> enumeration for more details.

## See Also


#### Reference
<a href="T_GSF_Media_WaveFormatChunk">WaveFormatChunk Class</a><br /><a href="N_GSF_Media">GSF.Media Namespace</a><br />