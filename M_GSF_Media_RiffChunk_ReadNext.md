# RiffChunk.ReadNext Method 
 

Attempts to read the next RIFF chunk from the *source* stream.

**Namespace:**&nbsp;<a href="N_GSF_Media">GSF.Media</a><br />**Assembly:**&nbsp;GSF.Media (in GSF.Media.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="T_GSF_Media_RiffChunk">RiffChunk</a> ReadNext(
	<a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> source
)
```

**VB**<br />
``` VB
Public Shared Function ReadNext ( 
	source As <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>
) As <a href="T_GSF_Media_RiffChunk">RiffChunk</a>
```

**C++**<br />
``` C++
public:
static <a href="T_GSF_Media_RiffChunk">RiffChunk</a>^ ReadNext(
	<a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>^ source
)
```

**F#**<br />
``` F#
static member ReadNext : 
        source : <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> -> <a href="T_GSF_Media_RiffChunk">RiffChunk</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Media.RiffChunk.ReadNext = function(source);
```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">System.IO.Stream</a><br />Source stream for next RIFF chunk.</dd></dl>

#### Return Value
Type: <a href="T_GSF_Media_RiffChunk">RiffChunk</a><br />Next RIFF chunk read from the *source* stream.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/2asft85a" target="_blank">InvalidOperationException</a></td><td>RIFF chunk too small, media file corrupted.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Media_RiffChunk">RiffChunk Class</a><br /><a href="N_GSF_Media">GSF.Media Namespace</a><br />