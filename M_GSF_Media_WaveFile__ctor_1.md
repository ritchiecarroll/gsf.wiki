# WaveFile Constructor (RiffHeaderChunk, WaveFormatChunk, WaveDataChunk, ListInfoChunk)
 

Creates a new empty in-memory wave file using existing constituent chunks.

**Namespace:**&nbsp;<a href="N_GSF_Media">GSF.Media</a><br />**Assembly:**&nbsp;GSF.Media (in GSF.Media.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>.Advanced)]
public WaveFile(
	<a href="T_GSF_Media_RiffHeaderChunk">RiffHeaderChunk</a> waveHeader,
	<a href="T_GSF_Media_WaveFormatChunk">WaveFormatChunk</a> waveFormat,
	<a href="T_GSF_Media_WaveDataChunk">WaveDataChunk</a> waveData,
	<a href="T_GSF_Media_ListInfoChunk">ListInfoChunk</a> listInfo = null
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>.Advanced)>
Public Sub New ( 
	waveHeader As <a href="T_GSF_Media_RiffHeaderChunk">RiffHeaderChunk</a>,
	waveFormat As <a href="T_GSF_Media_WaveFormatChunk">WaveFormatChunk</a>,
	waveData As <a href="T_GSF_Media_WaveDataChunk">WaveDataChunk</a>,
	Optional listInfo As <a href="T_GSF_Media_ListInfoChunk">ListInfoChunk</a> = Nothing
)
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>::Advanced)]
WaveFile(
	<a href="T_GSF_Media_RiffHeaderChunk">RiffHeaderChunk</a>^ waveHeader, 
	<a href="T_GSF_Media_WaveFormatChunk">WaveFormatChunk</a>^ waveFormat, 
	<a href="T_GSF_Media_WaveDataChunk">WaveDataChunk</a>^ waveData, 
	<a href="T_GSF_Media_ListInfoChunk">ListInfoChunk</a>^ listInfo = nullptr
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>.Advanced)>]
new : 
        waveHeader : <a href="T_GSF_Media_RiffHeaderChunk">RiffHeaderChunk</a> * 
        waveFormat : <a href="T_GSF_Media_WaveFormatChunk">WaveFormatChunk</a> * 
        waveData : <a href="T_GSF_Media_WaveDataChunk">WaveDataChunk</a> * 
        ?listInfo : <a href="T_GSF_Media_ListInfoChunk">ListInfoChunk</a> 
(* Defaults:
        let _listInfo = defaultArg listInfo null
*)
-> WaveFile
```

**JavaScript**<br />
``` JavaScript
GSF.Media.WaveFile = function(waveHeader, waveFormat, waveData, listInfo);
```


#### Parameters
&nbsp;<dl><dt>waveHeader</dt><dd>Type: <a href="T_GSF_Media_RiffHeaderChunk">GSF.Media.RiffHeaderChunk</a><br />A <a href="T_GSF_Media_WaveDataChunk">WaveDataChunk</a> data object</dd><dt>waveFormat</dt><dd>Type: <a href="T_GSF_Media_WaveFormatChunk">GSF.Media.WaveFormatChunk</a><br />A <a href="T_GSF_Media_WaveFormatChunk">WaveFormatChunk</a> format object.</dd><dt>waveData</dt><dd>Type: <a href="T_GSF_Media_WaveDataChunk">GSF.Media.WaveDataChunk</a><br />A <a href="T_GSF_Media_RiffHeaderChunk">RiffHeaderChunk</a> header object.</dd><dt>listInfo (Optional)</dt><dd>Type: <a href="T_GSF_Media_ListInfoChunk">GSF.Media.ListInfoChunk</a><br />Optional <a href="T_GSF_Media_ListInfoChunk">ListInfoChunk</a> object.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Media_WaveFile">WaveFile Class</a><br /><a href="Overload_GSF_Media_WaveFile__ctor">WaveFile Overload</a><br /><a href="N_GSF_Media">GSF.Media Namespace</a><br />