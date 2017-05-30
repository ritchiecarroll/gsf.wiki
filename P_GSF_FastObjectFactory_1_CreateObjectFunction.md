# FastObjectFactory(*T*).CreateObjectFunction Property 
 

Gets delegate that quickly creates new instance of the specified type.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/bb534960" target="_blank">Func</a><T> CreateObjectFunction { get; }
```

**VB**<br />
``` VB
Public Shared ReadOnly Property CreateObjectFunction As <a href="http://msdn2.microsoft.com/en-us/library/bb534960" target="_blank">Func</a>(Of T)
	Get
```

**C++**<br />
``` C++
public:
static property <a href="http://msdn2.microsoft.com/en-us/library/bb534960" target="_blank">Func</a><T>^ CreateObjectFunction {
	<a href="http://msdn2.microsoft.com/en-us/library/bb534960" target="_blank">Func</a><T>^ get ();
}
```

**F#**<br />
``` F#
static member CreateObjectFunction : <a href="http://msdn2.microsoft.com/en-us/library/bb534960" target="_blank">Func</a><'T> with get

```

**JavaScript**<br />
``` JavaScript
GSF.FastObjectFactory.get_CreateObjectFunction = function();

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/bb534960" target="_blank">Func</a>(<a href="T_GSF_FastObjectFactory_1">*T*</a>)

## See Also


#### Reference
<a href="T_GSF_FastObjectFactory_1">FastObjectFactory(T) Class</a><br /><a href="N_GSF">GSF Namespace</a><br />