# WaveDataReader.FromStream Method 
 

Creates a <a href="T_GSF_Media_WaveDataReader">WaveDataReader</a> instance created from a WAV stream.

**Namespace:**&nbsp;<a href="N_GSF_Media">GSF.Media</a><br />**Assembly:**&nbsp;GSF.Media (in GSF.Media.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="T_GSF_Media_WaveDataReader">WaveDataReader</a> FromStream(
	<a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> waveStream
)
```

**VB**<br />
``` VB
Public Shared Function FromStream ( 
	waveStream As <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>
) As <a href="T_GSF_Media_WaveDataReader">WaveDataReader</a>
```

**C++**<br />
``` C++
public:
static <a href="T_GSF_Media_WaveDataReader">WaveDataReader</a>^ FromStream(
	<a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>^ waveStream
)
```

**F#**<br />
``` F#
static member FromStream : 
        waveStream : <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> -> <a href="T_GSF_Media_WaveDataReader">WaveDataReader</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Media.WaveDataReader.FromStream = function(waveStream);
```


#### Parameters
&nbsp;<dl><dt>waveStream</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">System.IO.Stream</a><br />The WAV stream. The data in the stream must include all headers that would be present in a WAV file.</dd></dl>

#### Return Value
Type: <a href="T_GSF_Media_WaveDataReader">WaveDataReader</a><br />The WaveData instance created from a WAV stream.

## Remarks
This method is similar to the <a href="M_GSF_Media_WaveDataReader__ctor_1">WaveDataReader(Stream)</a> constructor, however this method will first search the stream for a format chunk in order to set up the WaveData object with proper format info.

## See Also


#### Reference
<a href="T_GSF_Media_WaveDataReader">WaveDataReader Class</a><br /><a href="N_GSF_Media">GSF.Media Namespace</a><br />