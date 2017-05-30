# SingleOccurrenceAction.ExecuteWithoutWait Method 
 

Registers this callback to occur once all blocking call complete. This function will return immediately and the callback may or may not be run. Only one callback will be executed by this class and it will be the first one to call either ExecuteWithoutWait(Action) or <a href="M_GSF_Threading_SingleOccurrenceAction_ExecuteAndWait">ExecuteAndWait(Action)</a>.

**Namespace:**&nbsp;<a href="N_GSF_Threading">GSF.Threading</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void ExecuteWithoutWait(
	<a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">Action</a> callback = null
)
```

**VB**<br />
``` VB
Public Sub ExecuteWithoutWait ( 
	Optional callback As <a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">Action</a> = Nothing
)
```

**C++**<br />
``` C++
public:
void ExecuteWithoutWait(
	<a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">Action</a>^ callback = nullptr
)
```

**F#**<br />
``` F#
member ExecuteWithoutWait : 
        ?callback : <a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">Action</a> 
(* Defaults:
        let _callback = defaultArg callback null
*)
-> unit 

```

**JavaScript**<br />
``` JavaScript
function ExecuteWithoutWait(callback);
```


#### Parameters
&nbsp;<dl><dt>callback (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">System.Action</a><br />the callback to execute</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Threading_SingleOccurrenceAction">SingleOccurrenceAction Class</a><br /><a href="N_GSF_Threading">GSF.Threading Namespace</a><br />