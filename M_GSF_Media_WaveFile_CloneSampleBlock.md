# WaveFile.CloneSampleBlock Method 
 

Performs a deep clone of all the channel samples in a sample block.

**Namespace:**&nbsp;<a href="N_GSF_Media">GSF.Media</a><br />**Assembly:**&nbsp;GSF.Media (in GSF.Media.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="T_GSF_LittleBinaryValue">LittleBinaryValue</a>[] CloneSampleBlock(
	<a href="T_GSF_LittleBinaryValue">LittleBinaryValue</a>[] samples
)
```

**VB**<br />
``` VB
Public Shared Function CloneSampleBlock ( 
	samples As <a href="T_GSF_LittleBinaryValue">LittleBinaryValue</a>()
) As <a href="T_GSF_LittleBinaryValue">LittleBinaryValue</a>()
```

**C++**<br />
``` C++
public:
static array<<a href="T_GSF_LittleBinaryValue">LittleBinaryValue</a>^>^ CloneSampleBlock(
	array<<a href="T_GSF_LittleBinaryValue">LittleBinaryValue</a>^>^ samples
)
```

**F#**<br />
``` F#
static member CloneSampleBlock : 
        samples : <a href="T_GSF_LittleBinaryValue">LittleBinaryValue</a>[] -> <a href="T_GSF_LittleBinaryValue">LittleBinaryValue</a>[] 

```

**JavaScript**<br />
``` JavaScript
GSF.Media.WaveFile.CloneSampleBlock = function(samples);
```


#### Parameters
&nbsp;<dl><dt>samples</dt><dd>Type: <a href="T_GSF_LittleBinaryValue">GSF.LittleBinaryValue</a>[]<br />Sample block to clone.</dd></dl>

#### Return Value
Type: <a href="T_GSF_LittleBinaryValue">LittleBinaryValue</a>[]<br />A deep clone of all the channel samples in a sample block.

## See Also


#### Reference
<a href="T_GSF_Media_WaveFile">WaveFile Class</a><br /><a href="N_GSF_Media">GSF.Media Namespace</a><br />