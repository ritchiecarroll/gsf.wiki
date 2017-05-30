# WaveFile.Combine Method (WaveFile[])
 

Combines wave files together, all starting at the same time, into a single file. This has the effect of playing two sound tracks simultaneously.

**Namespace:**&nbsp;<a href="N_GSF_Media">GSF.Media</a><br />**Assembly:**&nbsp;GSF.Media (in GSF.Media.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="T_GSF_Media_WaveFile">WaveFile</a> Combine(
	params <a href="T_GSF_Media_WaveFile">WaveFile</a>[] waveFiles
)
```

**VB**<br />
``` VB
Public Shared Function Combine ( 
	ParamArray waveFiles As <a href="T_GSF_Media_WaveFile">WaveFile</a>()
) As <a href="T_GSF_Media_WaveFile">WaveFile</a>
```

**C++**<br />
``` C++
public:
static <a href="T_GSF_Media_WaveFile">WaveFile</a>^ Combine(
	... array<<a href="T_GSF_Media_WaveFile">WaveFile</a>^>^ waveFiles
)
```

**F#**<br />
``` F#
static member Combine : 
        waveFiles : <a href="T_GSF_Media_WaveFile">WaveFile</a>[] -> <a href="T_GSF_Media_WaveFile">WaveFile</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Media.WaveFile.Combine = function(... waveFiles);
```


#### Parameters
&nbsp;<dl><dt>waveFiles</dt><dd>Type: <a href="T_GSF_Media_WaveFile">GSF.Media.WaveFile</a>[]<br />Wave files to combine</dd></dl>

#### Return Value
Type: <a href="T_GSF_Media_WaveFile">WaveFile</a><br />Combined wave files.

## Remarks

This overload "equalizes" the volume of each source wave file. To specify a desired volume for each combined wave file use the <a href="M_GSF_Media_WaveFile_Combine_1">Combine(WaveFile[], Double[])</a> overload that takes a series of volumes as a parameter.

Resulting sounds will overlap; no truncation is performed. Final wave file length will equal length of longest source file.

Combining sounds files with non-PCM based audio formats will have unexpected results.


## See Also


#### Reference
<a href="T_GSF_Media_WaveFile">WaveFile Class</a><br /><a href="Overload_GSF_Media_WaveFile_Combine">Combine Overload</a><br /><a href="N_GSF_Media">GSF.Media Namespace</a><br />