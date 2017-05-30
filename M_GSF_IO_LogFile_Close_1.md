# LogFile.Close Method (Boolean)
 

Closes the <a href="T_GSF_IO_LogFile">LogFile</a> if it is open.

**Namespace:**&nbsp;<a href="N_GSF_IO">GSF.IO</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void Close(
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> flushQueuedEntries
)
```

**VB**<br />
``` VB
Public Sub Close ( 
	flushQueuedEntries As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
)
```

**C++**<br />
``` C++
public:
void Close(
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> flushQueuedEntries
)
```

**F#**<br />
``` F#
member Close : 
        flushQueuedEntries : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
function Close(flushQueuedEntries);
```


#### Parameters
&nbsp;<dl><dt>flushQueuedEntries</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />true, if queued log entries are to be written to the <a href="T_GSF_IO_LogFile">LogFile</a>; otherwise, false.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_IO_LogFile">LogFile Class</a><br /><a href="Overload_GSF_IO_LogFile_Close">Close Overload</a><br /><a href="N_GSF_IO">GSF.IO Namespace</a><br />