# Timbre.EvenHarmonicSeries Method 
 

Generates an even harmonic series for the given frequency and time.

**Namespace:**&nbsp;<a href="N_GSF_Media_Music">GSF.Media.Music</a><br />**Assembly:**&nbsp;GSF.Media (in GSF.Media.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> EvenHarmonicSeries(
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> frequency,
	<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long</a> sampleIndex,
	<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long</a> samplePeriod,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> sampleRate
)
```

**VB**<br />
``` VB
Public Shared Function EvenHarmonicSeries ( 
	frequency As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>,
	sampleIndex As <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Long</a>,
	samplePeriod As <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Long</a>,
	sampleRate As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> EvenHarmonicSeries(
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> frequency, 
	<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long long</a> sampleIndex, 
	<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long long</a> samplePeriod, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> sampleRate
)
```

**F#**<br />
``` F#
static member EvenHarmonicSeries : 
        frequency : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> * 
        sampleIndex : <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">int64</a> * 
        samplePeriod : <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">int64</a> * 
        sampleRate : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Media.Music.Timbre.EvenHarmonicSeries = function(frequency, sampleIndex, samplePeriod, sampleRate);
```


#### Parameters
&nbsp;<dl><dt>frequency</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Fundamental frequency of the desired note in Hz.</dd><dt>sampleIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">System.Int64</a><br />Sample index (represents time anywhere from zero to full length of song).</dd><dt>samplePeriod</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">System.Int64</a><br />If useful, total period for note in whole samples per second (i.e., seconds of time * *sampleRate*) over which to compute timbre.</dd><dt>sampleRate</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Number of samples per second.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a><br />The amplitude for a simulated clarinet note at the given time.

## Remarks
This method computes an amplitude representing the acoustic pressure of an even harmonic series of the given frequency for the given time. Algorithm: Sin(2f) + Sin(4f)/3 + Sin(6f)/5, etc.

## See Also


#### Reference
<a href="T_GSF_Media_Music_Timbre">Timbre Class</a><br /><a href="N_GSF_Media_Music">GSF.Media.Music Namespace</a><br />