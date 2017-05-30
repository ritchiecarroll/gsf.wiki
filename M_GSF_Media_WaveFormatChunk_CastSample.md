# WaveFormatChunk.CastSample Method 
 

Casts sample value to its equivalent native type based on defined <a href="P_GSF_Media_WaveFormatChunk_BitsPerSample">BitsPerSample</a> and <a href="P_GSF_Media_WaveFormatChunk_AudioFormat">AudioFormat</a>.

**Namespace:**&nbsp;<a href="N_GSF_Media">GSF.Media</a><br />**Assembly:**&nbsp;GSF.Media (in GSF.Media.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="T_GSF_LittleBinaryValue">LittleBinaryValue</a> CastSample(
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> sample
)
```

**VB**<br />
``` VB
Public Function CastSample ( 
	sample As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>
) As <a href="T_GSF_LittleBinaryValue">LittleBinaryValue</a>
```

**C++**<br />
``` C++
public:
<a href="T_GSF_LittleBinaryValue">LittleBinaryValue</a>^ CastSample(
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> sample
)
```

**F#**<br />
``` F#
member CastSample : 
        sample : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> -> <a href="T_GSF_LittleBinaryValue">LittleBinaryValue</a> 

```

**JavaScript**<br />
``` JavaScript
function CastSample(sample);
```


#### Parameters
&nbsp;<dl><dt>sample</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Sample value.</dd></dl>

#### Return Value
Type: <a href="T_GSF_LittleBinaryValue">LittleBinaryValue</a><br />Sample value cast to its equivalent native type based on defined <a href="P_GSF_Media_WaveFormatChunk_BitsPerSample">BitsPerSample</a> and <a href="P_GSF_Media_WaveFormatChunk_AudioFormat">AudioFormat</a>.

## See Also


#### Reference
<a href="T_GSF_Media_WaveFormatChunk">WaveFormatChunk Class</a><br /><a href="N_GSF_Media">GSF.Media Namespace</a><br />