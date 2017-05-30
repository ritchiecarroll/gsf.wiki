# LogicalThreadLocal(*T*) Constructor (Func(*T*))
 

Creates a new instance of the <a href="T_GSF_Threading_LogicalThreadLocal_1">LogicalThreadLocal(T)</a> class.

**Namespace:**&nbsp;<a href="N_GSF_Threading">GSF.Threading</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public LogicalThreadLocal(
	<a href="http://msdn2.microsoft.com/en-us/library/bb534960" target="_blank">Func</a><T> newObjectFactory
)
```

**VB**<br />
``` VB
Public Sub New ( 
	newObjectFactory As <a href="http://msdn2.microsoft.com/en-us/library/bb534960" target="_blank">Func</a>(Of T)
)
```

**C++**<br />
``` C++
public:
LogicalThreadLocal(
	<a href="http://msdn2.microsoft.com/en-us/library/bb534960" target="_blank">Func</a><T>^ newObjectFactory
)
```

**F#**<br />
``` F#
new : 
        newObjectFactory : <a href="http://msdn2.microsoft.com/en-us/library/bb534960" target="_blank">Func</a><'T> -> LogicalThreadLocal
```

**JavaScript**<br />
``` JavaScript
GSF.Threading.LogicalThreadLocal = function(newObjectFactory);
```


#### Parameters
&nbsp;<dl><dt>newObjectFactory</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb534960" target="_blank">System.Func</a>(<a href="T_GSF_Threading_LogicalThreadLocal_1">*T*</a>)<br />Factory to produce the initial value when accessing uninitialized values.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Threading_LogicalThreadLocal_1">LogicalThreadLocal(T) Class</a><br /><a href="Overload_GSF_Threading_LogicalThreadLocal_1__ctor">LogicalThreadLocal(T) Overload</a><br /><a href="N_GSF_Threading">GSF.Threading Namespace</a><br />