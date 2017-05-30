# WaveFile.AmplitudeScalar Property 
 

Returns the amplitude scalar for the given bits per sample of the WaveFile (i.e., maximum value for given <a href="P_GSF_Media_WaveFile_BitsPerSample">BitsPerSample</a>).

**Namespace:**&nbsp;<a href="N_GSF_Media">GSF.Media</a><br />**Assembly:**&nbsp;GSF.Media (in GSF.Media.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> AmplitudeScalar { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property AmplitudeScalar As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>
	Get
```

**C++**<br />
``` C++
public:
property <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> AmplitudeScalar {
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> get ();
}
```

**F#**<br />
``` F#
member AmplitudeScalar : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> with get

```

**JavaScript**<br />
``` JavaScript
function get_AmplitudeScalar();

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>

## Remarks
This defines a scaling factor (essentially a maximum value) used for integer based wave file formats. Floating point wave file formats do not need such scaling.

## See Also


#### Reference
<a href="T_GSF_Media_WaveFile">WaveFile Class</a><br /><a href="N_GSF_Media">GSF.Media Namespace</a><br />