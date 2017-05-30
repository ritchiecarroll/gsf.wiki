# WaveFormatChunk.ByteRate Property 
 

Gets or sets the byte rate used for buffer estimation.

**Namespace:**&nbsp;<a href="N_GSF_Media">GSF.Media</a><br />**Assembly:**&nbsp;GSF.Media (in GSF.Media.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> ByteRate { get; set; }
```

**VB**<br />
``` VB
Public Property ByteRate As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
property <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> ByteRate {
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> value);
}
```

**F#**<br />
``` F#
member ByteRate : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_ByteRate();
function set_ByteRate(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>

## Remarks

This property is not usually changed. It will be automatically calculated for new wave files.

This is typically just the arithmetic result of: <a href="P_GSF_Media_WaveFormatChunk_SampleRate">SampleRate</a> * <a href="P_GSF_Media_WaveFormatChunk_Channels">Channels</a> * <a href="P_GSF_Media_WaveFormatChunk_BitsPerSample">BitsPerSample</a> / 8. However, this value can be changed as needed to accommodate better buffer estimations during data read cycle.


## See Also


#### Reference
<a href="T_GSF_Media_WaveFormatChunk">WaveFormatChunk Class</a><br /><a href="N_GSF_Media">GSF.Media Namespace</a><br />