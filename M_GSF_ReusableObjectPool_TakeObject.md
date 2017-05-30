# ReusableObjectPool.TakeObject Method (Type)
 

Gets an object from the pool, or creates a new one if no pool items are available.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> TakeObject(
	<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> type
)
```

**VB**<br />
``` VB
Public Shared Function TakeObject ( 
	type As <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^ TakeObject(
	<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>^ type
)
```

**F#**<br />
``` F#
static member TakeObject : 
        type : <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> -> <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.ReusableObjectPool.TakeObject = function(type);
```


#### Parameters
&nbsp;<dl><dt>type</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">System.Type</a><br />Type of object to get from pool.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a><br />An available object from the pool, or a new one if no pool items are available.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/2asft85a" target="_blank">InvalidOperationException</a></td><td>*type* does not support parameterless public constructor.</td></tr></table>

## Remarks
If *type* implements <a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>, the pool will attach to the item's <a href="E_GSF_ISupportLifecycle_Disposed">Disposed</a> event such that the object can be automatically restored to the pool upon <a href="http://msdn2.microsoft.com/en-us/library/es4s3w1d" target="_blank">Dispose()</a>. It will be up to class implementors to make sure <a href="M_GSF_ISupportLifecycle_Initialize">Initialize()</a> makes the class ready for use as this method will always be called for an object being taken from the pool.

## See Also


#### Reference
<a href="T_GSF_ReusableObjectPool">ReusableObjectPool Class</a><br /><a href="Overload_GSF_ReusableObjectPool_TakeObject">TakeObject Overload</a><br /><a href="N_GSF">GSF Namespace</a><br />