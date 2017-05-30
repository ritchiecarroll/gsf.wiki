# ReusableObjectPool(*T*).ReturnObject Method 
 

Returns object to the pool.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void ReturnObject(
	T item
)
```

**VB**<br />
``` VB
Public Sub ReturnObject ( 
	item As T
)
```

**C++**<br />
``` C++
public:
void ReturnObject(
	T item
)
```

**F#**<br />
``` F#
member ReturnObject : 
        item : 'T -> unit 

```

**JavaScript**<br />
``` JavaScript
function ReturnObject(item);
```


#### Parameters
&nbsp;<dl><dt>item</dt><dd>Type: <a href="T_GSF_ReusableObjectPool_1">*T*</a><br />Reference to the object being returned.</dd></dl>

## Remarks
If type of *T* implements <a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>, the pool will automatically return the item to the pool when the <a href="E_GSF_ISupportLifecycle_Disposed">Disposed</a> event is raised, usually when the object's <a href="http://msdn2.microsoft.com/en-us/library/es4s3w1d" target="_blank">Dispose()</a> method is called.

## See Also


#### Reference
<a href="T_GSF_ReusableObjectPool_1">ReusableObjectPool(T) Class</a><br /><a href="N_GSF">GSF Namespace</a><br />