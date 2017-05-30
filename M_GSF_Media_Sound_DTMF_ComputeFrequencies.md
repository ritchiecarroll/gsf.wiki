# DTMF.ComputeFrequencies Method 
 

Computes a dual-tone multi-frequency sound for the given <a href="T_GSF_Media_Sound_DTMF">DTMF</a> information and time.

**Namespace:**&nbsp;<a href="N_GSF_Media_Sound">GSF.Media.Sound</a><br />**Assembly:**&nbsp;GSF.Media (in GSF.Media.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> ComputeFrequencies(
	<a href="T_GSF_Media_Sound_DTMF">DTMF</a> tone,
	<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long</a> sampleIndex,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> sampleRate
)
```

**VB**<br />
``` VB
Public Shared Function ComputeFrequencies ( 
	tone As <a href="T_GSF_Media_Sound_DTMF">DTMF</a>,
	sampleIndex As <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Long</a>,
	sampleRate As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> ComputeFrequencies(
	<a href="T_GSF_Media_Sound_DTMF">DTMF</a>^ tone, 
	<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long long</a> sampleIndex, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> sampleRate
)
```

**F#**<br />
``` F#
static member ComputeFrequencies : 
        tone : <a href="T_GSF_Media_Sound_DTMF">DTMF</a> * 
        sampleIndex : <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">int64</a> * 
        sampleRate : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Media.Sound.DTMF.ComputeFrequencies = function(tone, sampleIndex, sampleRate);
```


#### Parameters
&nbsp;<dl><dt>tone</dt><dd>Type: <a href="T_GSF_Media_Sound_DTMF">GSF.Media.Sound.DTMF</a><br />Instance of the <a href="T_GSF_Media_Sound_DTMF">DTMF</a> specifying the duration as well as the low and high frequencies of the dual-tone.</dd><dt>sampleIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">System.Int64</a><br />Sample index (represents time anywhere from zero to full length of tone).</dd><dt>sampleRate</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Number of samples per second.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a><br />The amplitude for the dual-tone at the given time.

## Remarks
This method computes an amplitude representing the acoustic pressure of a <a href="T_GSF_Media_Sound_DTMF">DTMF</a> of the given frequency for the given time.

## See Also


#### Reference
<a href="T_GSF_Media_Sound_DTMF">DTMF Class</a><br /><a href="N_GSF_Media_Sound">GSF.Media.Sound Namespace</a><br />