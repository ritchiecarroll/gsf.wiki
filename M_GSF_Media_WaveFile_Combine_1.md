# WaveFile.Combine Method (WaveFile[], Double[])
 

Combines wave files together, all starting at the same time, into a single file. This has the effect of playing two sound tracks simultaneously.

**Namespace:**&nbsp;<a href="N_GSF_Media">GSF.Media</a><br />**Assembly:**&nbsp;GSF.Media (in GSF.Media.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="T_GSF_Media_WaveFile">WaveFile</a> Combine(
	<a href="T_GSF_Media_WaveFile">WaveFile</a>[] waveFiles,
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a>[] volumes
)
```

**VB**<br />
``` VB
Public Shared Function Combine ( 
	waveFiles As <a href="T_GSF_Media_WaveFile">WaveFile</a>(),
	volumes As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>()
) As <a href="T_GSF_Media_WaveFile">WaveFile</a>
```

**C++**<br />
``` C++
public:
static <a href="T_GSF_Media_WaveFile">WaveFile</a>^ Combine(
	array<<a href="T_GSF_Media_WaveFile">WaveFile</a>^>^ waveFiles, 
	array<<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a>>^ volumes
)
```

**F#**<br />
``` F#
static member Combine : 
        waveFiles : <a href="T_GSF_Media_WaveFile">WaveFile</a>[] * 
        volumes : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a>[] -> <a href="T_GSF_Media_WaveFile">WaveFile</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Media.WaveFile.Combine = function(waveFiles, volumes);
```


#### Parameters
&nbsp;<dl><dt>waveFiles</dt><dd>Type: <a href="T_GSF_Media_WaveFile">GSF.Media.WaveFile</a>[]<br />Wave files to combine</dd><dt>volumes</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a>[]<br />Volume for each wave file (0.0 to 1.0)</dd></dl>

#### Return Value
Type: <a href="T_GSF_Media_WaveFile">WaveFile</a><br />Combined wave files.

## Remarks

Cumulatively, volumes cannot exceed 1.0 - these volumes represent a fractional percentage of volume to be applied to each wave file.

Resulting sounds will overlap; no truncation is performed. Final wave file length will equal length of longest source file.

Combining sounds files with non-PCM based audio formats will have unexpected results.


## See Also


#### Reference
<a href="T_GSF_Media_WaveFile">WaveFile Class</a><br /><a href="Overload_GSF_Media_WaveFile_Combine">Combine Overload</a><br /><a href="N_GSF_Media">GSF.Media Namespace</a><br />