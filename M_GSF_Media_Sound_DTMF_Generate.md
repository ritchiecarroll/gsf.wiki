# DTMF.Generate Method (WaveFile, DTMF, Double)
 

Generates the specified dual-tone multi-frequency storing it in the specified <a href="T_GSF_Media_WaveFile">WaveFile</a>.

**Namespace:**&nbsp;<a href="N_GSF_Media_Sound">GSF.Media.Sound</a><br />**Assembly:**&nbsp;GSF.Media (in GSF.Media.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static void Generate(
	<a href="T_GSF_Media_WaveFile">WaveFile</a> destination,
	<a href="T_GSF_Media_Sound_DTMF">DTMF</a> tone,
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> volume
)
```

**VB**<br />
``` VB
Public Shared Sub Generate ( 
	destination As <a href="T_GSF_Media_WaveFile">WaveFile</a>,
	tone As <a href="T_GSF_Media_Sound_DTMF">DTMF</a>,
	volume As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>
)
```

**C++**<br />
``` C++
public:
static void Generate(
	<a href="T_GSF_Media_WaveFile">WaveFile</a>^ destination, 
	<a href="T_GSF_Media_Sound_DTMF">DTMF</a>^ tone, 
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> volume
)
```

**F#**<br />
``` F#
static member Generate : 
        destination : <a href="T_GSF_Media_WaveFile">WaveFile</a> * 
        tone : <a href="T_GSF_Media_Sound_DTMF">DTMF</a> * 
        volume : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
GSF.Media.Sound.DTMF.Generate = function(destination, tone, volume);
```


#### Parameters
&nbsp;<dl><dt>destination</dt><dd>Type: <a href="T_GSF_Media_WaveFile">GSF.Media.WaveFile</a><br /><a href="T_GSF_Media_WaveFile">WaveFile</a> used to store generated dual-tone multi-frequencies.</dd><dt>tone</dt><dd>Type: <a href="T_GSF_Media_Sound_DTMF">GSF.Media.Sound.DTMF</a><br />Dual-tone multi-frequency to generate.</dd><dt>volume</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Volume of generated dual-tones as a percentage (0 to 1).</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Media_Sound_DTMF">DTMF Class</a><br /><a href="Overload_GSF_Media_Sound_DTMF_Generate">Generate Overload</a><br /><a href="N_GSF_Media_Sound">GSF.Media.Sound Namespace</a><br />