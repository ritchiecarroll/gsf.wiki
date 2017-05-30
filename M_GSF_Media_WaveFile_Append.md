# WaveFile.Append Method 
 

Appends wave files together, one after another, into a single file.

**Namespace:**&nbsp;<a href="N_GSF_Media">GSF.Media</a><br />**Assembly:**&nbsp;GSF.Media (in GSF.Media.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="T_GSF_Media_WaveFile">WaveFile</a> Append(
	params <a href="T_GSF_Media_WaveFile">WaveFile</a>[] waveFiles
)
```

**VB**<br />
``` VB
Public Shared Function Append ( 
	ParamArray waveFiles As <a href="T_GSF_Media_WaveFile">WaveFile</a>()
) As <a href="T_GSF_Media_WaveFile">WaveFile</a>
```

**C++**<br />
``` C++
public:
static <a href="T_GSF_Media_WaveFile">WaveFile</a>^ Append(
	... array<<a href="T_GSF_Media_WaveFile">WaveFile</a>^>^ waveFiles
)
```

**F#**<br />
``` F#
static member Append : 
        waveFiles : <a href="T_GSF_Media_WaveFile">WaveFile</a>[] -> <a href="T_GSF_Media_WaveFile">WaveFile</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Media.WaveFile.Append = function(... waveFiles);
```


#### Parameters
&nbsp;<dl><dt>waveFiles</dt><dd>Type: <a href="T_GSF_Media_WaveFile">GSF.Media.WaveFile</a>[]<br />Wave files to append</dd></dl>

#### Return Value
Type: <a href="T_GSF_Media_WaveFile">WaveFile</a><br />Combined wave files.

## Remarks
Each resulting wave file is appending behind the next.

## See Also


#### Reference
<a href="T_GSF_Media_WaveFile">WaveFile Class</a><br /><a href="N_GSF_Media">GSF.Media Namespace</a><br />