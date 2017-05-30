# WaveFile.AddSamples Method 
 

Adds a series of samples, one per channel, to the wave file.

**Namespace:**&nbsp;<a href="N_GSF_Media">GSF.Media</a><br />**Assembly:**&nbsp;GSF.Media (in GSF.Media.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void AddSamples(
	params <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a>[] samples
)
```

**VB**<br />
``` VB
Public Sub AddSamples ( 
	ParamArray samples As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>()
)
```

**C++**<br />
``` C++
public:
void AddSamples(
	... array<<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a>>^ samples
)
```

**F#**<br />
``` F#
member AddSamples : 
        samples : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a>[] -> unit 

```

**JavaScript**<br />
``` JavaScript
function AddSamples(... samples);
```


#### Parameters
&nbsp;<dl><dt>samples</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a>[]<br />Samples to add to the wave file.</dd></dl>

## Remarks

You need to pass in one sample for each defined channel (e.g., if wave is configured for stereo you will need to pass in two parameters).
 Each sample will be cast to the appropriate size. Samples should be scaled by <a href="P_GSF_Media_WaveFile_AmplitudeScalar">AmplitudeScalar</a> for integer based wave file formats to make sure samples will fit into <a href="P_GSF_Media_WaveFile_BitsPerSample">BitsPerSample</a> defined by wave file.

## See Also


#### Reference
<a href="T_GSF_Media_WaveFile">WaveFile Class</a><br /><a href="N_GSF_Media">GSF.Media Namespace</a><br />