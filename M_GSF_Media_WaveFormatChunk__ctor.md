# WaveFormatChunk Constructor (RiffChunk, Stream)
 

Reads a new <a href="T_GSF_Media_WaveFormatChunk">WaveFormatChunk</a> from the specified stream.

**Namespace:**&nbsp;<a href="N_GSF_Media">GSF.Media</a><br />**Assembly:**&nbsp;GSF.Media (in GSF.Media.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public WaveFormatChunk(
	<a href="T_GSF_Media_RiffChunk">RiffChunk</a> preRead,
	<a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> source
)
```

**VB**<br />
``` VB
Public Sub New ( 
	preRead As <a href="T_GSF_Media_RiffChunk">RiffChunk</a>,
	source As <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>
)
```

**C++**<br />
``` C++
public:
WaveFormatChunk(
	<a href="T_GSF_Media_RiffChunk">RiffChunk</a>^ preRead, 
	<a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>^ source
)
```

**F#**<br />
``` F#
new : 
        preRead : <a href="T_GSF_Media_RiffChunk">RiffChunk</a> * 
        source : <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> -> WaveFormatChunk
```

**JavaScript**<br />
``` JavaScript
GSF.Media.WaveFormatChunk = function(preRead, source);
```


#### Parameters
&nbsp;<dl><dt>preRead</dt><dd>Type: <a href="T_GSF_Media_RiffChunk">GSF.Media.RiffChunk</a><br />Pre-parsed <a href="T_GSF_Media_RiffChunk">RiffChunk</a> header.</dd><dt>source</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">System.IO.Stream</a><br />Source stream to read data from.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/2asft85a" target="_blank">InvalidOperationException</a></td><td>WAVE format or extra parameters section too small, wave file corrupted.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/ms143418" target="_blank">InvalidDataException</a></td><td>Invalid bit rate encountered - wave file bit rates must be a multiple of 8.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Media_WaveFormatChunk">WaveFormatChunk Class</a><br /><a href="Overload_GSF_Media_WaveFormatChunk__ctor">WaveFormatChunk Overload</a><br /><a href="N_GSF_Media">GSF.Media Namespace</a><br />