# InterprocessCache.WaitForLoad Method (Int32)
 

Blocks current thread and waits for specified *millisecondsTimeout* for any pending load to complete.

**Namespace:**&nbsp;<a href="N_GSF_IO">GSF.IO</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual void WaitForLoad(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> millisecondsTimeout
)
```

**VB**<br />
``` VB
Public Overridable Sub WaitForLoad ( 
	millisecondsTimeout As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
)
```

**C++**<br />
``` C++
public:
virtual void WaitForLoad(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> millisecondsTimeout
)
```

**F#**<br />
``` F#
abstract WaitForLoad : 
        millisecondsTimeout : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> unit 
override WaitForLoad : 
        millisecondsTimeout : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> unit 
```

**JavaScript**<br />
``` JavaScript
function WaitForLoad(millisecondsTimeout);
```


#### Parameters
&nbsp;<dl><dt>millisecondsTimeout</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The number of milliseconds to wait, or <a href="http://msdn2.microsoft.com/en-us/library/65fh19xy" target="_blank">Infinite</a>(-1) to wait indefinitely.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_IO_InterprocessCache">InterprocessCache Class</a><br /><a href="Overload_GSF_IO_InterprocessCache_WaitForLoad">WaitForLoad Overload</a><br /><a href="N_GSF_IO">GSF.IO Namespace</a><br />