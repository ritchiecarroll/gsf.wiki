# WaveFile.Load Method (Stream, Boolean)
 

Creates a new in-memory wave loaded from an existing wave audio stream.

**Namespace:**&nbsp;<a href="N_GSF_Media">GSF.Media</a><br />**Assembly:**&nbsp;GSF.Media (in GSF.Media.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="T_GSF_Media_WaveFile">WaveFile</a> Load(
	<a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> source,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> loadData = true
)
```

**VB**<br />
``` VB
Public Shared Function Load ( 
	source As <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>,
	Optional loadData As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a> = true
) As <a href="T_GSF_Media_WaveFile">WaveFile</a>
```

**C++**<br />
``` C++
public:
static <a href="T_GSF_Media_WaveFile">WaveFile</a>^ Load(
	<a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>^ source, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> loadData = true
)
```

**F#**<br />
``` F#
static member Load : 
        source : <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> * 
        ?loadData : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
(* Defaults:
        let _loadData = defaultArg loadData true
*)
-> <a href="T_GSF_Media_WaveFile">WaveFile</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Media.WaveFile.Load = function(source, loadData);
```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">System.IO.Stream</a><br />Stream of WAV formatted audio data to load.</dd><dt>loadData (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Determines if wave data should be loaded into memory.</dd></dl>

#### Return Value
Type: <a href="T_GSF_Media_WaveFile">WaveFile</a><br />In-memory representation of wave file.

## See Also


#### Reference
<a href="T_GSF_Media_WaveFile">WaveFile Class</a><br /><a href="Overload_GSF_Media_WaveFile_Load">Load Overload</a><br /><a href="N_GSF_Media">GSF.Media Namespace</a><br />