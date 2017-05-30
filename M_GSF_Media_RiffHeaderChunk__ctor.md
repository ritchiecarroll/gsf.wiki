# RiffHeaderChunk Constructor (RiffChunk, Stream, String)
 

Reads a new RIFF header from the specified stream.

**Namespace:**&nbsp;<a href="N_GSF_Media">GSF.Media</a><br />**Assembly:**&nbsp;GSF.Media (in GSF.Media.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public RiffHeaderChunk(
	<a href="T_GSF_Media_RiffChunk">RiffChunk</a> preRead,
	<a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> source,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> format
)
```

**VB**<br />
``` VB
Public Sub New ( 
	preRead As <a href="T_GSF_Media_RiffChunk">RiffChunk</a>,
	source As <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>,
	format As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
)
```

**C++**<br />
``` C++
public:
RiffHeaderChunk(
	<a href="T_GSF_Media_RiffChunk">RiffChunk</a>^ preRead, 
	<a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>^ source, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ format
)
```

**F#**<br />
``` F#
new : 
        preRead : <a href="T_GSF_Media_RiffChunk">RiffChunk</a> * 
        source : <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> * 
        format : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> RiffHeaderChunk
```

**JavaScript**<br />
``` JavaScript
GSF.Media.RiffHeaderChunk = function(preRead, source, format);
```


#### Parameters
&nbsp;<dl><dt>preRead</dt><dd>Type: <a href="T_GSF_Media_RiffChunk">GSF.Media.RiffChunk</a><br />Pre-parsed <a href="T_GSF_Media_RiffChunk">RiffChunk</a> header.</dd><dt>source</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">System.IO.Stream</a><br />Source stream to read data from.</dd><dt>format</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Expected RIFF media format (e.g., "WAVE").</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*format* cannot be null.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>*format* must be extactly 4 characters in length.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Media_RiffHeaderChunk">RiffHeaderChunk Class</a><br /><a href="Overload_GSF_Media_RiffHeaderChunk__ctor">RiffHeaderChunk Overload</a><br /><a href="N_GSF_Media">GSF.Media Namespace</a><br />