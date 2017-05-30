# DedicatedSynchronizedOperation Constructor (Action, Action(Exception), Boolean)
 

Creates a new instance of the <a href="T_GSF_Threading_LongSynchronizedOperation">LongSynchronizedOperation</a> class.

**Namespace:**&nbsp;<a href="N_GSF_Threading">GSF.Threading</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public DedicatedSynchronizedOperation(
	<a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">Action</a> action,
	<a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>> exceptionAction,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> isBackground
)
```

**VB**<br />
``` VB
Public Sub New ( 
	action As <a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">Action</a>,
	exceptionAction As <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>),
	isBackground As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
)
```

**C++**<br />
``` C++
public:
DedicatedSynchronizedOperation(
	<a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">Action</a>^ action, 
	<a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>^>^ exceptionAction, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> isBackground
)
```

**F#**<br />
``` F#
new : 
        action : <a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">Action</a> * 
        exceptionAction : <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>> * 
        isBackground : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> -> DedicatedSynchronizedOperation
```

**JavaScript**<br />
``` JavaScript
GSF.Threading.DedicatedSynchronizedOperation = function(action, exceptionAction, isBackground);
```


#### Parameters
&nbsp;<dl><dt>action</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">System.Action</a><br />The action to be performed during this operation.</dd><dt>exceptionAction</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">System.Action</a>(<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>)<br />The action to be performed if an exception is thrown from the action.</dd><dt>isBackground</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Specifies if this operation will be a background thread.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Threading_DedicatedSynchronizedOperation">DedicatedSynchronizedOperation Class</a><br /><a href="Overload_GSF_Threading_DedicatedSynchronizedOperation__ctor">DedicatedSynchronizedOperation Overload</a><br /><a href="N_GSF_Threading">GSF.Threading Namespace</a><br />