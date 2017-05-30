# ManagedThreads.Cancel Method 
 

Removes a queued thread from thread pool if still queued, if allowAbort is True aborts the thread if executing (standard or queued)

**Namespace:**&nbsp;<a href="N_GSF_Threading">GSF.Threading</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static void Cancel(
	<a href="T_GSF_Threading_ManagedThread">ManagedThread</a> item,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> allowAbort,
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> stateInfo
)
```

**VB**<br />
``` VB
Public Shared Sub Cancel ( 
	item As <a href="T_GSF_Threading_ManagedThread">ManagedThread</a>,
	allowAbort As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>,
	stateInfo As <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>
)
```

**C++**<br />
``` C++
public:
static void Cancel(
	<a href="T_GSF_Threading_ManagedThread">ManagedThread</a>^ item, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> allowAbort, 
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^ stateInfo
)
```

**F#**<br />
``` F#
static member Cancel : 
        item : <a href="T_GSF_Threading_ManagedThread">ManagedThread</a> * 
        allowAbort : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> * 
        stateInfo : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
GSF.Threading.ManagedThreads.Cancel = function(item, allowAbort, stateInfo);
```


#### Parameters
&nbsp;<dl><dt>item</dt><dd>Type: <a href="T_GSF_Threading_ManagedThread">GSF.Threading.ManagedThread</a><br />Thread to cancel</dd><dt>allowAbort</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Set to True to abort thread if executing</dd><dt>stateInfo</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />An object that contains application-specific information, such as state, which can be used by the thread being aborted.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Threading_ManagedThreads">ManagedThreads Class</a><br /><a href="N_GSF_Threading">GSF.Threading Namespace</a><br />