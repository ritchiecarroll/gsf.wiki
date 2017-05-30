# SynchronizedOperationBase Constructor (Action)
 

Creates a new instance of the <a href="T_GSF_Threading_SynchronizedOperationBase">SynchronizedOperationBase</a> class.

**Namespace:**&nbsp;<a href="N_GSF_Threading">GSF.Threading</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected SynchronizedOperationBase(
	<a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">Action</a> action
)
```

**VB**<br />
``` VB
Protected Sub New ( 
	action As <a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">Action</a>
)
```

**C++**<br />
``` C++
protected:
SynchronizedOperationBase(
	<a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">Action</a>^ action
)
```

**F#**<br />
``` F#
new : 
        action : <a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">Action</a> -> SynchronizedOperationBase
```

**JavaScript**<br />
``` JavaScript
GSF.Threading.SynchronizedOperationBase = function(action);
```


#### Parameters
&nbsp;<dl><dt>action</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">System.Action</a><br />The action to be performed during this operation.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Threading_SynchronizedOperationBase">SynchronizedOperationBase Class</a><br /><a href="Overload_GSF_Threading_SynchronizedOperationBase__ctor">SynchronizedOperationBase Overload</a><br /><a href="N_GSF_Threading">GSF.Threading Namespace</a><br />