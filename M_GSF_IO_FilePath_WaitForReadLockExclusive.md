# FilePath.WaitForReadLockExclusive Method (String)
 

Waits for the default duration (5 seconds) for read access on a file.

**Namespace:**&nbsp;<a href="N_GSF_IO">GSF.IO</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static void WaitForReadLockExclusive(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> fileName
)
```

**VB**<br />
``` VB
Public Shared Sub WaitForReadLockExclusive ( 
	fileName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
)
```

**C++**<br />
``` C++
public:
static void WaitForReadLockExclusive(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ fileName
)
```

**F#**<br />
``` F#
static member WaitForReadLockExclusive : 
        fileName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
GSF.IO.FilePath.WaitForReadLockExclusive = function(fileName);
```


#### Parameters
&nbsp;<dl><dt>fileName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The name of the file to wait for to obtain read access.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_IO_FilePath">FilePath Class</a><br /><a href="Overload_GSF_IO_FilePath_WaitForReadLockExclusive">WaitForReadLockExclusive Overload</a><br /><a href="N_GSF_IO">GSF.IO Namespace</a><br />