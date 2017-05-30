# Timbre.AngularFrequency Method 
 

Computes the angular frequency for the given time.

**Namespace:**&nbsp;<a href="N_GSF_Media_Music">GSF.Media.Music</a><br />**Assembly:**&nbsp;GSF.Media (in GSF.Media.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> AngularFrequency(
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> frequency,
	<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long</a> sampleIndex,
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> sampleRate
)
```

**VB**<br />
``` VB
Public Shared Function AngularFrequency ( 
	frequency As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>,
	sampleIndex As <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Long</a>,
	sampleRate As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> AngularFrequency(
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> frequency, 
	<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long long</a> sampleIndex, 
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> sampleRate
)
```

**F#**<br />
``` F#
static member AngularFrequency : 
        frequency : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> * 
        sampleIndex : <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">int64</a> * 
        sampleRate : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> -> <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Media.Music.Timbre.AngularFrequency = function(frequency, sampleIndex, sampleRate);
```


#### Parameters
&nbsp;<dl><dt>frequency</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Frequency in Hz.</dd><dt>sampleIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">System.Int64</a><br />Sample index (represents time anywhere from zero to full length of song).</dd><dt>sampleRate</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Number of samples per second.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a><br />The computed angular frequency in radians per second at given time.

## See Also


#### Reference
<a href="T_GSF_Media_Music_Timbre">Timbre Class</a><br /><a href="N_GSF_Media_Music">GSF.Media.Music Namespace</a><br />