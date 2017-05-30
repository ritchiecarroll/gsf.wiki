# DynamicObjectPool(*T*) Constructor 
 

Creates a new Resource Queue.

**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public DynamicObjectPool(
	<a href="http://msdn2.microsoft.com/en-us/library/bb534960" target="_blank">Func</a><T> instance,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> targetCount
)
```

**VB**<br />
``` VB
Public Sub New ( 
	instance As <a href="http://msdn2.microsoft.com/en-us/library/bb534960" target="_blank">Func</a>(Of T),
	targetCount As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
)
```

**C++**<br />
``` C++
public:
DynamicObjectPool(
	<a href="http://msdn2.microsoft.com/en-us/library/bb534960" target="_blank">Func</a><T>^ instance, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> targetCount
)
```

**F#**<br />
``` F#
new : 
        instance : <a href="http://msdn2.microsoft.com/en-us/library/bb534960" target="_blank">Func</a><'T> * 
        targetCount : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> DynamicObjectPool
```

**JavaScript**<br />
``` JavaScript
GSF.Collections.DynamicObjectPool = function(instance, targetCount);
```


#### Parameters
&nbsp;<dl><dt>instance</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb534960" target="_blank">System.Func</a>(<a href="T_GSF_Collections_DynamicObjectPool_1">*T*</a>)<br />A delegate that will return the necessary queue.</dd><dt>targetCount</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />the ideal number of objects that are always pending on the queue.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Collections_DynamicObjectPool_1">DynamicObjectPool(T) Class</a><br /><a href="N_GSF_Collections">GSF.Collections Namespace</a><br />