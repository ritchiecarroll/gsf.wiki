# FileProcessorEventArgs Constructor 
 

Creates a new instance of the <a href="T_GSF_IO_FileProcessorEventArgs">FileProcessorEventArgs</a> class.

**Namespace:**&nbsp;<a href="N_GSF_IO">GSF.IO</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public FileProcessorEventArgs(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> fullPath,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> alreadyProcessed
)
```

**VB**<br />
``` VB
Public Sub New ( 
	fullPath As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	alreadyProcessed As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
)
```

**C++**<br />
``` C++
public:
FileProcessorEventArgs(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ fullPath, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> alreadyProcessed
)
```

**F#**<br />
``` F#
new : 
        fullPath : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        alreadyProcessed : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> -> FileProcessorEventArgs
```

**JavaScript**<br />
``` JavaScript
GSF.IO.FileProcessorEventArgs = function(fullPath, alreadyProcessed);
```


#### Parameters
&nbsp;<dl><dt>fullPath</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The full path to the file to be processed.</dd><dt>alreadyProcessed</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Flag indicating whether this file has been processed before.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_IO_FileProcessorEventArgs">FileProcessorEventArgs Class</a><br /><a href="N_GSF_IO">GSF.IO Namespace</a><br />