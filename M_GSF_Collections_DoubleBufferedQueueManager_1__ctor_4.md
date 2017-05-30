# DoubleBufferedQueueManager(*T*) Constructor (Action(IList(*T*)), Action(Exception))
 

Creates a new instance of the <a href="T_GSF_Collections_DoubleBufferedQueueManager_1">DoubleBufferedQueueManager(T)</a> class.

**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public DoubleBufferedQueueManager(
	<a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a><T>> itemHandler,
	<a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>> exceptionHandler
)
```

**VB**<br />
``` VB
Public Sub New ( 
	itemHandler As <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a>(Of T)),
	exceptionHandler As <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>)
)
```

**C++**<br />
``` C++
public:
DoubleBufferedQueueManager(
	<a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a><T>^>^ itemHandler, 
	<a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>^>^ exceptionHandler
)
```

**F#**<br />
``` F#
new : 
        itemHandler : <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a><'T>> * 
        exceptionHandler : <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>> -> DoubleBufferedQueueManager
```

**JavaScript**<br />
``` JavaScript
GSF.Collections.DoubleBufferedQueueManager = function(itemHandler, exceptionHandler);
```


#### Parameters
&nbsp;<dl><dt>itemHandler</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">System.Action</a>(<a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a>(<a href="T_GSF_Collections_DoubleBufferedQueueManager_1">*T*</a>))<br />The method to handle processing of queued items.</dd><dt>exceptionHandler</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">System.Action</a>(<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>)<br />The method to handle exceptions that occur when processing items.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Collections_DoubleBufferedQueueManager_1">DoubleBufferedQueueManager(T) Class</a><br /><a href="Overload_GSF_Collections_DoubleBufferedQueueManager_1__ctor">DoubleBufferedQueueManager(T) Overload</a><br /><a href="N_GSF_Collections">GSF.Collections Namespace</a><br />