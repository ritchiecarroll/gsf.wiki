# CachedFileStream.Flush Method (Boolean)
 

Clears buffers for this stream and causes any buffered data to be written to the file, and also clears all intermediate file buffers.

**Namespace:**&nbsp;<a href="N_GSF_IO">GSF.IO</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void Flush(
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> flushToDisk
)
```

**VB**<br />
``` VB
Public Sub Flush ( 
	flushToDisk As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
)
```

**C++**<br />
``` C++
public:
void Flush(
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> flushToDisk
)
```

**F#**<br />
``` F#
member Flush : 
        flushToDisk : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
function Flush(flushToDisk);
```


#### Parameters
&nbsp;<dl><dt>flushToDisk</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />true to flush all intermediate file buffers; otherwise, false.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/hccy4eyd" target="_blank">IOException</a></td><td>An I/O error occurs.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_IO_CachedFileStream">CachedFileStream Class</a><br /><a href="Overload_GSF_IO_CachedFileStream_Flush">Flush Overload</a><br /><a href="N_GSF_IO">GSF.IO Namespace</a><br />