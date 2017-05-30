# ReusableObjectPool Class
 

**Note: This API is now obsolete.**

Represents a reusable object pool that can be used by an application.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.ReusableObjectPool<br />
**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/fwz0y5c2" target="_blank">ObsoleteAttribute</a>("It is not recommended to use this class because the need for pooling is rare and implementations of pooling can be dangerous.")]
public static class ReusableObjectPool
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/fwz0y5c2" target="_blank">ObsoleteAttribute</a>("It is not recommended to use this class because the need for pooling is rare and implementations of pooling can be dangerous.")>
Public NotInheritable Class ReusableObjectPool
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/fwz0y5c2" target="_blank">ObsoleteAttribute</a>(L"It is not recommended to use this class because the need for pooling is rare and implementations of pooling can be dangerous.")]
public ref class ReusableObjectPool abstract sealed
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
[<SealedAttribute>]
[<<a href="http://msdn2.microsoft.com/en-us/library/fwz0y5c2" target="_blank">ObsoleteAttribute</a>("It is not recommended to use this class because the need for pooling is rare and implementations of pooling can be dangerous.")>]
type ReusableObjectPool =  class end
```

**JavaScript**<br />
``` JavaScript
GSF.ReusableObjectPool = function();

Type.createClass(
	'GSF.ReusableObjectPool');
```

The ReusableObjectPool type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_ReusableObjectPool_Clear">Clear</a></td><td>
Releases all the objects currently cached in the specified pool.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_ReusableObjectPool_ReturnObject">ReturnObject</a></td><td>
Returns object to the pool.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_ReusableObjectPool_SetPoolSize">SetPoolSize</a></td><td>
Allocates the pool to the desired *size*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_ReusableObjectPool_TakeObject">TakeObject(Type)</a></td><td>
Gets an object from the pool, or creates a new one if no pool items are available.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_ReusableObjectPool_TakeObject__1">TakeObject(T)(Type)</a></td><td>
Gets an object from the pool, or creates a new one if no pool items are available.</td></tr></table>&nbsp;
<a href="#reusableobjectpool-class">Back to Top</a>

## Remarks

See <a href="T_GSF_ReusableObjectPool_1">ReusableObjectPool(T)</a> for more details on using object pooling.

ReusableObjectPool should be used when you only have the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of an object available (such as when you are using reflection), otherwise you should use the generic <a href="T_GSF_ReusableObjectPool_1">ReusableObjectPool(T)</a>.


## See Also


#### Reference
<a href="N_GSF">GSF Namespace</a><br />