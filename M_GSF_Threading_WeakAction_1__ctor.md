# WeakAction(*T*) Constructor 
 

Creates a WeakAction.

**Namespace:**&nbsp;<a href="N_GSF_Threading">GSF.Threading</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public WeakAction(
	<a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><T> callback
)
```

**VB**<br />
``` VB
Public Sub New ( 
	callback As <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a>(Of T)
)
```

**C++**<br />
``` C++
public:
WeakAction(
	<a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><T>^ callback
)
```

**F#**<br />
``` F#
new : 
        callback : <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><'T> -> WeakAction
```

**JavaScript**<br />
``` JavaScript
GSF.Threading.WeakAction = function(callback);
```


#### Parameters
&nbsp;<dl><dt>callback</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">System.Action</a>(<a href="T_GSF_Threading_WeakAction_1">*T*</a>)<br />The callback.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Threading_WeakAction_1">WeakAction(T) Class</a><br /><a href="N_GSF_Threading">GSF.Threading Namespace</a><br />