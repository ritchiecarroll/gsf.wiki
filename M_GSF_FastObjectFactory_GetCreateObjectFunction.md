# FastObjectFactory.GetCreateObjectFunction Method (Type)
 

Gets delegate that creates new instance of the *type*.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/bb534960" target="_blank">Func</a><<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>> GetCreateObjectFunction(
	<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> type
)
```

**VB**<br />
``` VB
Public Shared Function GetCreateObjectFunction ( 
	type As <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/bb534960" target="_blank">Func</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>)
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/bb534960" target="_blank">Func</a><<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^>^ GetCreateObjectFunction(
	<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>^ type
)
```

**F#**<br />
``` F#
static member GetCreateObjectFunction : 
        type : <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> -> <a href="http://msdn2.microsoft.com/en-us/library/bb534960" target="_blank">Func</a><<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>> 

```

**JavaScript**<br />
``` JavaScript
GSF.FastObjectFactory.GetCreateObjectFunction = function(type);
```


#### Parameters
&nbsp;<dl><dt>type</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">System.Type</a><br />Type of object to create quickly.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/bb534960" target="_blank">Func</a>(<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>)<br />Delegate to use to quickly create new objects.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/2asft85a" target="_blank">InvalidOperationException</a></td><td>*type* does not support parameterless public constructor.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_FastObjectFactory">FastObjectFactory Class</a><br /><a href="Overload_GSF_FastObjectFactory_GetCreateObjectFunction">GetCreateObjectFunction Overload</a><br /><a href="N_GSF">GSF Namespace</a><br />