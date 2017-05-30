# MixedSynchronizedOperation Constructor (Action, Action(Exception))
 

Creates a new instance of the <a href="T_GSF_Threading_MixedSynchronizedOperation">MixedSynchronizedOperation</a> class.

**Namespace:**&nbsp;<a href="N_GSF_Threading">GSF.Threading</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public MixedSynchronizedOperation(
	<a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">Action</a> action,
	<a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>> exceptionAction
)
```

**VB**<br />
``` VB
Public Sub New ( 
	action As <a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">Action</a>,
	exceptionAction As <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>)
)
```

**C++**<br />
``` C++
public:
MixedSynchronizedOperation(
	<a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">Action</a>^ action, 
	<a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>^>^ exceptionAction
)
```

**F#**<br />
``` F#
new : 
        action : <a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">Action</a> * 
        exceptionAction : <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>> -> MixedSynchronizedOperation
```

**JavaScript**<br />
``` JavaScript
GSF.Threading.MixedSynchronizedOperation = function(action, exceptionAction);
```


#### Parameters
&nbsp;<dl><dt>action</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">System.Action</a><br />The action to be performed during this operation.</dd><dt>exceptionAction</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">System.Action</a>(<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>)<br />The action to be performed if an exception is thrown from the action.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Threading_MixedSynchronizedOperation">MixedSynchronizedOperation Class</a><br /><a href="Overload_GSF_Threading_MixedSynchronizedOperation__ctor">MixedSynchronizedOperation Overload</a><br /><a href="N_GSF_Threading">GSF.Threading Namespace</a><br />