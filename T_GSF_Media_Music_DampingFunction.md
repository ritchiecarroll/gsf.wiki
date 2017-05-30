# DampingFunction Delegate
 

Provides a function signature for methods that damp an amplitude representing a lowering of the acoustic pressure over time.

**Namespace:**&nbsp;<a href="N_GSF_Media_Music">GSF.Media.Music</a><br />**Assembly:**&nbsp;GSF.Media (in GSF.Media.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public delegate <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> DampingFunction(
	<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long</a> sampleIndex,
	<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long</a> samplePeriod,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> sampleRate
)
```

**VB**<br />
``` VB
Public Delegate Function DampingFunction ( 
	sampleIndex As <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Long</a>,
	samplePeriod As <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Long</a>,
	sampleRate As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>
```

**C++**<br />
``` C++
public delegate <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> DampingFunction(
	<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long long</a> sampleIndex, 
	<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long long</a> samplePeriod, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> sampleRate
)
```

**F#**<br />
``` F#
type DampingFunction = 
    delegate of 
        sampleIndex : <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">int64</a> * 
        samplePeriod : <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">int64</a> * 
        sampleRate : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a>
```

**JavaScript**<br />
``` JavaScript
function(sampleIndex, samplePeriod, sampleRate);
```


#### Parameters
&nbsp;<dl><dt>sampleIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">System.Int64</a><br />Sample index (0 to *samplePeriod* - 1).</dd><dt>samplePeriod</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">System.Int64</a><br />Total period, in whole samples per second (i.e., seconds of time * *sampleRate*), over which to perform damping.</dd><dt>sampleRate</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Number of samples per second, if useful for calculation.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a><br />Scaling factor in the range of zero to one used to damp an amplitude at the given sample index.

## See Also


#### Reference
<a href="N_GSF_Media_Music">GSF.Media.Music Namespace</a><br />