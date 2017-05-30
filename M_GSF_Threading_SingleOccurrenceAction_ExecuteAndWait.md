# SingleOccurrenceAction.ExecuteAndWait Method 
 

Signals this class and waits for all blockers to exit before calling the .. If called concurrently, the calling thread blocks until the  completes. If called from within the , the function returns immediately. The same thread calling this method will always call the . Only one callback will be executed by this class and it will be the first one to call either <a href="M_GSF_Threading_SingleOccurrenceAction_ExecuteWithoutWait">ExecuteWithoutWait(Action)</a> or ExecuteAndWait(Action).

**Namespace:**&nbsp;<a href="N_GSF_Threading">GSF.Threading</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void ExecuteAndWait(
	<a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">Action</a> callback = null
)
```

**VB**<br />
``` VB
Public Sub ExecuteAndWait ( 
	Optional callback As <a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">Action</a> = Nothing
)
```

**C++**<br />
``` C++
public:
void ExecuteAndWait(
	<a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">Action</a>^ callback = nullptr
)
```

**F#**<br />
``` F#
member ExecuteAndWait : 
        ?callback : <a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">Action</a> 
(* Defaults:
        let _callback = defaultArg callback null
*)
-> unit 

```

**JavaScript**<br />
``` JavaScript
function ExecuteAndWait(callback);
```


#### Parameters
&nbsp;<dl><dt>callback (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">System.Action</a><br />the callback to execute</dd></dl>

#### Return Value
Type: <br />

## See Also


#### Reference
<a href="T_GSF_Threading_SingleOccurrenceAction">SingleOccurrenceAction Class</a><br /><a href="N_GSF_Threading">GSF.Threading Namespace</a><br />