# ReusableObjectPool(*T*).TakeObject Method 
 

Gets an object from the pool, or creates a new one if no pool items are available.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public T TakeObject()
```

**VB**<br />
``` VB
Public Function TakeObject As T
```

**C++**<br />
``` C++
public:
T TakeObject()
```

**F#**<br />
``` F#
member TakeObject : unit -> 'T 

```

**JavaScript**<br />
``` JavaScript
function TakeObject();
```


#### Return Value
Type: <a href="T_GSF_ReusableObjectPool_1">*T*</a><br />An available object from the pool, or a new one if no pool items are available.

## Remarks
If type of *T* implements <a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>, the pool will attach to the item's <a href="E_GSF_ISupportLifecycle_Disposed">Disposed</a> event such that the object can be automatically restored to the pool upon <a href="http://msdn2.microsoft.com/en-us/library/es4s3w1d" target="_blank">Dispose()</a>. It will be up to class implementors to make sure <a href="M_GSF_ISupportLifecycle_Initialize">Initialize()</a> makes the class ready for use as this method will always be called for an object being taken from the pool.

## See Also


#### Reference
<a href="T_GSF_ReusableObjectPool_1">ReusableObjectPool(T) Class</a><br /><a href="N_GSF">GSF Namespace</a><br />