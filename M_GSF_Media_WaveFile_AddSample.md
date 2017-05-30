# WaveFile.AddSample Method 
 

Add the sample to the wave file.

**Namespace:**&nbsp;<a href="N_GSF_Media">GSF.Media</a><br />**Assembly:**&nbsp;GSF.Media (in GSF.Media.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void AddSample(
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> sample
)
```

**VB**<br />
``` VB
Public Sub AddSample ( 
	sample As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>
)
```

**C++**<br />
``` C++
public:
void AddSample(
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> sample
)
```

**F#**<br />
``` F#
member AddSample : 
        sample : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
function AddSample(sample);
```


#### Parameters
&nbsp;<dl><dt>sample</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Sample to add to the wave file.</dd></dl>

## Remarks

Sample is applied to all channels and cast to the appropriate size. Sample should be scaled by <a href="P_GSF_Media_WaveFile_AmplitudeScalar">AmplitudeScalar</a> for integer based wave file formats to make sure sample will fit into <a href="P_GSF_Media_WaveFile_BitsPerSample">BitsPerSample</a> defined by wave file.

If you have samples to apply to individual channels (e.g., for a stereo format), use the <a href="M_GSF_Media_WaveFile_AddSamples">AddSamples(Double[])</a> method instead.


## See Also


#### Reference
<a href="T_GSF_Media_WaveFile">WaveFile Class</a><br /><a href="N_GSF_Media">GSF.Media Namespace</a><br />