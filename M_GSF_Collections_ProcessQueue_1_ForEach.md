# ProcessQueue(*T*).ForEach Method 
 

Performs the specified action on each element of the <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.

**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual void ForEach(
	<a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><T> action
)
```

**VB**<br />
``` VB
Public Overridable Sub ForEach ( 
	action As <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a>(Of T)
)
```

**C++**<br />
``` C++
public:
virtual void ForEach(
	<a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><T>^ action
)
```

**F#**<br />
``` F#
abstract ForEach : 
        action : <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><'T> -> unit 
override ForEach : 
        action : <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><'T> -> unit 
```

**JavaScript**<br />
``` JavaScript
function ForEach(action);
```


#### Parameters
&nbsp;<dl><dt>action</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">System.Action</a>(<a href="T_GSF_Collections_ProcessQueue_1">*T*</a>)<br />The Action delegate to perform on each element of the <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>action is null.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T) Class</a><br /><a href="N_GSF_Collections">GSF.Collections Namespace</a><br />