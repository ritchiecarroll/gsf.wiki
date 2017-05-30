# WaveFormatChunk.BitsPerSample Property 
 

Gets or sets number of bits-per-sample in the <a href="T_GSF_Media_WaveFile">WaveFile</a>.

**Namespace:**&nbsp;<a href="N_GSF_Media">GSF.Media</a><br />**Assembly:**&nbsp;GSF.Media (in GSF.Media.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">short</a> BitsPerSample { get; set; }
```

**VB**<br />
``` VB
Public Property BitsPerSample As <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">Short</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
property <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">short</a> BitsPerSample {
	<a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">short</a> get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">short</a> value);
}
```

**F#**<br />
``` F#
member BitsPerSample : <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">int16</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_BitsPerSample();
function set_BitsPerSample(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">Int16</a>

## Remarks
This property defines the number of bits-per-sample (e.g., 8, 16, 24, 32, etc.) used by each sample in a block of samples - effectively the data sample size. See BitsPerSample enumeration for more details.

## See Also


#### Reference
<a href="T_GSF_Media_WaveFormatChunk">WaveFormatChunk Class</a><br /><a href="N_GSF_Media">GSF.Media Namespace</a><br />