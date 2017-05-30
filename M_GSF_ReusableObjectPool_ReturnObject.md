# ReusableObjectPool.ReturnObject Method 
 

Returns object to the pool.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static void ReturnObject(
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> item
)
```

**VB**<br />
``` VB
Public Shared Sub ReturnObject ( 
	item As <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>
)
```

**C++**<br />
``` C++
public:
static void ReturnObject(
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^ item
)
```

**F#**<br />
``` F#
static member ReturnObject : 
        item : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
GSF.ReusableObjectPool.ReturnObject = function(item);
```


#### Parameters
&nbsp;<dl><dt>item</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />Reference to the object being returned.</dd></dl>

## Remarks
If type of *item* implements <a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>, the pool will automatically return the item to the pool when the <a href="E_GSF_ISupportLifecycle_Disposed">Disposed</a> event is raised, usually when the object's <a href="http://msdn2.microsoft.com/en-us/library/es4s3w1d" target="_blank">Dispose()</a> method is called.

## See Also


#### Reference
<a href="T_GSF_ReusableObjectPool">ReusableObjectPool Class</a><br /><a href="N_GSF">GSF Namespace</a><br />