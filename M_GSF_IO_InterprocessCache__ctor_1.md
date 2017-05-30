# InterprocessCache Constructor (Int32)
 

Creates a new instance of the <a href="T_GSF_IO_InterprocessCache">InterprocessCache</a> with the specified number of *maximumConcurrentLocks*.

**Namespace:**&nbsp;<a href="N_GSF_IO">GSF.IO</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public InterprocessCache(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> maximumConcurrentLocks
)
```

**VB**<br />
``` VB
Public Sub New ( 
	maximumConcurrentLocks As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
)
```

**C++**<br />
``` C++
public:
InterprocessCache(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> maximumConcurrentLocks
)
```

**F#**<br />
``` F#
new : 
        maximumConcurrentLocks : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> InterprocessCache
```

**JavaScript**<br />
``` JavaScript
GSF.IO.InterprocessCache = function(maximumConcurrentLocks);
```


#### Parameters
&nbsp;<dl><dt>maximumConcurrentLocks</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Maximum concurrent reader locks to allow.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_IO_InterprocessCache">InterprocessCache Class</a><br /><a href="Overload_GSF_IO_InterprocessCache__ctor">InterprocessCache Overload</a><br /><a href="N_GSF_IO">GSF.IO Namespace</a><br />