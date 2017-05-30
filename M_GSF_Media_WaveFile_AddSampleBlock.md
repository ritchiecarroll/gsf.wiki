# WaveFile.AddSampleBlock Method 
 

Adds a block of samples in native format to the wave file (e.g., if <a href="P_GSF_Media_WaveFile_BitsPerSample">BitsPerSample</a> = 16, parameters need to be Int16 values). Note that <a href="T_GSF_LittleBinaryValue">LittleBinaryValue</a> parameter type is implicitly castable to common native types, including floating points.

**Namespace:**&nbsp;<a href="N_GSF_Media">GSF.Media</a><br />**Assembly:**&nbsp;GSF.Media (in GSF.Media.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void AddSampleBlock(
	params <a href="T_GSF_LittleBinaryValue">LittleBinaryValue</a>[] samples
)
```

**VB**<br />
``` VB
Public Sub AddSampleBlock ( 
	ParamArray samples As <a href="T_GSF_LittleBinaryValue">LittleBinaryValue</a>()
)
```

**C++**<br />
``` C++
public:
void AddSampleBlock(
	... array<<a href="T_GSF_LittleBinaryValue">LittleBinaryValue</a>^>^ samples
)
```

**F#**<br />
``` F#
member AddSampleBlock : 
        samples : <a href="T_GSF_LittleBinaryValue">LittleBinaryValue</a>[] -> unit 

```

**JavaScript**<br />
``` JavaScript
function AddSampleBlock(... samples);
```


#### Parameters
&nbsp;<dl><dt>samples</dt><dd>Type: <a href="T_GSF_LittleBinaryValue">GSF.LittleBinaryValue</a>[]<br />Samples to add to the wave file.</dd></dl>

## Remarks

You need to pass in one sample for each defined channel (e.g., if wave is configured for stereo you will need to pass in two parameters).
 You should only add values that match the wave file's <a href="P_GSF_Media_WaveFile_BitsPerSample">BitsPerSample</a> (e.g., if wave file is configured for 16-bits only pass in Int16 values, casting if necessary).

## See Also


#### Reference
<a href="T_GSF_Media_WaveFile">WaveFile Class</a><br /><a href="N_GSF_Media">GSF.Media Namespace</a><br />