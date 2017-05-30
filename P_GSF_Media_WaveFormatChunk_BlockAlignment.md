# WaveFormatChunk.BlockAlignment Property 
 

Gets or sets the block size of a complete sample of data (i.e., samples for all channels of data at one instant in time).

**Namespace:**&nbsp;<a href="N_GSF_Media">GSF.Media</a><br />**Assembly:**&nbsp;GSF.Media (in GSF.Media.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">short</a> BlockAlignment { get; set; }
```

**VB**<br />
``` VB
Public Property BlockAlignment As <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">Short</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
property <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">short</a> BlockAlignment {
	<a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">short</a> get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">short</a> value);
}
```

**F#**<br />
``` F#
member BlockAlignment : <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">int16</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_BlockAlignment();
function set_BlockAlignment(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">Int16</a>

## Remarks

This property is not usually changed. It will be automatically calculated for new wave files.

This is typically just the arithmetic result of: <a href="P_GSF_Media_WaveFormatChunk_Channels">Channels</a> * <a href="P_GSF_Media_WaveFormatChunk_BitsPerSample">BitsPerSample</a> / 8. However, this value can be changed as needed to accommodate even block-alignment of non-standard <a href="P_GSF_Media_WaveFormatChunk_BitsPerSample">BitsPerSample</a> values.


## See Also


#### Reference
<a href="T_GSF_Media_WaveFormatChunk">WaveFormatChunk Class</a><br /><a href="N_GSF_Media">GSF.Media Namespace</a><br />