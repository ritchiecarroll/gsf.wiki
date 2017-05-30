# FilePath.WaitForReadLockExclusive Method (String, Double)
 

Waits for read access on a file for the specified number of seconds.

**Namespace:**&nbsp;<a href="N_GSF_IO">GSF.IO</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static void WaitForReadLockExclusive(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> fileName,
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> secondsToWait
)
```

**VB**<br />
``` VB
Public Shared Sub WaitForReadLockExclusive ( 
	fileName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	secondsToWait As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>
)
```

**C++**<br />
``` C++
public:
static void WaitForReadLockExclusive(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ fileName, 
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> secondsToWait
)
```

**F#**<br />
``` F#
static member WaitForReadLockExclusive : 
        fileName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        secondsToWait : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
GSF.IO.FilePath.WaitForReadLockExclusive = function(fileName, secondsToWait);
```


#### Parameters
&nbsp;<dl><dt>fileName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The name of the file to wait for to obtain read access.</dd><dt>secondsToWait</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The time to wait for in seconds to obtain read access on a file. Set to zero to wait infinitely.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_IO_FilePath">FilePath Class</a><br /><a href="Overload_GSF_IO_FilePath_WaitForReadLockExclusive">WaitForReadLockExclusive Overload</a><br /><a href="N_GSF_IO">GSF.IO Namespace</a><br />