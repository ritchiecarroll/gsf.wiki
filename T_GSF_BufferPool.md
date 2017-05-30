# BufferPool Class
 

**Note: This API is now obsolete.**

Represents a common buffer pool that can be used by an application.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.BufferPool<br />
**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/fwz0y5c2" target="_blank">ObsoleteAttribute</a>("It is not recommended to use this class because the need for pooling is rare and implementations of pooling can be dangerous.")]
public static class BufferPool
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/fwz0y5c2" target="_blank">ObsoleteAttribute</a>("It is not recommended to use this class because the need for pooling is rare and implementations of pooling can be dangerous.")>
Public NotInheritable Class BufferPool
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/fwz0y5c2" target="_blank">ObsoleteAttribute</a>(L"It is not recommended to use this class because the need for pooling is rare and implementations of pooling can be dangerous.")]
public ref class BufferPool abstract sealed
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
[<SealedAttribute>]
[<<a href="http://msdn2.microsoft.com/en-us/library/fwz0y5c2" target="_blank">ObsoleteAttribute</a>("It is not recommended to use this class because the need for pooling is rare and implementations of pooling can be dangerous.")>]
type BufferPool =  class end
```

**JavaScript**<br />
``` JavaScript
GSF.BufferPool = function();

Type.createClass(
	'GSF.BufferPool');
```

The BufferPool type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_BufferPool_Clear">Clear</a></td><td>
Releases all the buffers currently cached in the pool.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_BufferPool_ReturnBuffer">ReturnBuffer</a></td><td>
Returns a buffer to the pool.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_BufferPool_TakeBuffer">TakeBuffer</a></td><td>
Gets a buffer of at least the specified size from the pool.</td></tr></table>&nbsp;
<a href="#bufferpool-class">Back to Top</a>

## Remarks

The buffer pool is statically created at application startup and is available for all components and classes within an application domain. Every time you need to use a buffer, you take one from the pool, use it, and return it to the pool when done.

It is very important to return the buffer to the pool when you are finished using it. If you are using a buffer scoped within a method, make sure to use a try/finally so that you can take the buffer within the try and return the buffer within the finally. If you are using a buffer as a member scoped class field, make sure you use the standard dispose pattern and return the buffer in the <a href="http://msdn2.microsoft.com/en-us/library/es4s3w1d" target="_blank">Dispose()</a> method.

Internally this class simply wraps a static instance of the WCF <a href="http://msdn2.microsoft.com/en-us/library/ms405814" target="_blank">BufferManager</a>.


## See Also


#### Reference
<a href="N_GSF">GSF Namespace</a><br />