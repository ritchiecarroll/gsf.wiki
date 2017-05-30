# WaveDataReader Constructor (WaveFormatChunk, Stream)
 

Creates a new instance of the <a href="T_GSF_Media_WaveDataReader">WaveDataReader</a> class.

**Namespace:**&nbsp;<a href="N_GSF_Media">GSF.Media</a><br />**Assembly:**&nbsp;GSF.Media (in GSF.Media.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public WaveDataReader(
	<a href="T_GSF_Media_WaveFormatChunk">WaveFormatChunk</a> waveFormat,
	<a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> waveStream
)
```

**VB**<br />
``` VB
Public Sub New ( 
	waveFormat As <a href="T_GSF_Media_WaveFormatChunk">WaveFormatChunk</a>,
	waveStream As <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>
)
```

**C++**<br />
``` C++
public:
WaveDataReader(
	<a href="T_GSF_Media_WaveFormatChunk">WaveFormatChunk</a>^ waveFormat, 
	<a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>^ waveStream
)
```

**F#**<br />
``` F#
new : 
        waveFormat : <a href="T_GSF_Media_WaveFormatChunk">WaveFormatChunk</a> * 
        waveStream : <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> -> WaveDataReader
```

**JavaScript**<br />
``` JavaScript
GSF.Media.WaveDataReader = function(waveFormat, waveStream);
```


#### Parameters
&nbsp;<dl><dt>waveFormat</dt><dd>Type: <a href="T_GSF_Media_WaveFormatChunk">GSF.Media.WaveFormatChunk</a><br />The format of the wave stream.</dd><dt>waveStream</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">System.IO.Stream</a><br />The stream containing wave data.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Media_WaveDataReader">WaveDataReader Class</a><br /><a href="Overload_GSF_Media_WaveDataReader__ctor">WaveDataReader Overload</a><br /><a href="N_GSF_Media">GSF.Media Namespace</a><br />