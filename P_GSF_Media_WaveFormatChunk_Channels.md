# WaveFormatChunk.Channels Property 
 

Gets or sets number of audio channels in the <a href="T_GSF_Media_WaveFile">WaveFile</a>.

**Namespace:**&nbsp;<a href="N_GSF_Media">GSF.Media</a><br />**Assembly:**&nbsp;GSF.Media (in GSF.Media.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">short</a> Channels { get; set; }
```

**VB**<br />
``` VB
Public Property Channels As <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">Short</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
property <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">short</a> Channels {
	<a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">short</a> get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">short</a> value);
}
```

**F#**<br />
``` F#
member Channels : <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">int16</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_Channels();
function set_Channels(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">Int16</a>

## Remarks
This property defines the number of channels (e.g., mono = 1, stereo = 2, etc.) defined in each sample block. See <a href="T_GSF_Media_DataChannels">DataChannels</a> enumeration for more details.

## See Also


#### Reference
<a href="T_GSF_Media_WaveFormatChunk">WaveFormatChunk Class</a><br /><a href="N_GSF_Media">GSF.Media Namespace</a><br />