# InterprocessReaderWriterLock Constructor (String, Int32)
 

Creates a new instance of the <a href="T_GSF_Threading_InterprocessReaderWriterLock">InterprocessReaderWriterLock</a> associated with the specified *name* that identifies a source object needing concurrency locking.

**Namespace:**&nbsp;<a href="N_GSF_Threading">GSF.Threading</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public InterprocessReaderWriterLock(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> name,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> maximumConcurrentLocks
)
```

**VB**<br />
``` VB
Public Sub New ( 
	name As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	maximumConcurrentLocks As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
)
```

**C++**<br />
``` C++
public:
InterprocessReaderWriterLock(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ name, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> maximumConcurrentLocks
)
```

**F#**<br />
``` F#
new : 
        name : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        maximumConcurrentLocks : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> InterprocessReaderWriterLock
```

**JavaScript**<br />
``` JavaScript
GSF.Threading.InterprocessReaderWriterLock = function(name, maximumConcurrentLocks);
```


#### Parameters
&nbsp;<dl><dt>name</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Identifying name of source object needing concurrency locking (e.g., a path and file name).</dd><dt>maximumConcurrentLocks</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Maximum concurrent reader locks to allow.</dd></dl>

## Remarks
If more reader locks are requested than the *maximumConcurrentLocks*, excess reader locks will simply wait until a lock is available (i.e., one of the existing reads completes).

## See Also


#### Reference
<a href="T_GSF_Threading_InterprocessReaderWriterLock">InterprocessReaderWriterLock Class</a><br /><a href="Overload_GSF_Threading_InterprocessReaderWriterLock__ctor">InterprocessReaderWriterLock Overload</a><br /><a href="N_GSF_Threading">GSF.Threading Namespace</a><br />