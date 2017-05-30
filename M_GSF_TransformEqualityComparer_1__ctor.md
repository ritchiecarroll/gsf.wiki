# TransformEqualityComparer(*T*) Constructor 
 

Creates a new instance of the <a href="T_GSF_TransformEqualityComparer_1">TransformEqualityComparer(T)</a> class.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public TransformEqualityComparer(
	<a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a><T, <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>> transformFunction
)
```

**VB**<br />
``` VB
Public Sub New ( 
	transformFunction As <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a>(Of T, <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>)
)
```

**C++**<br />
``` C++
public:
TransformEqualityComparer(
	<a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a><T, <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^>^ transformFunction
)
```

**F#**<br />
``` F#
new : 
        transformFunction : <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a><'T, <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>> -> TransformEqualityComparer
```

**JavaScript**<br />
``` JavaScript
GSF.TransformEqualityComparer = function(transformFunction);
```


#### Parameters
&nbsp;<dl><dt>transformFunction</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(<a href="T_GSF_TransformEqualityComparer_1">*T*</a>, <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>)<br />The function used to transform source objects to the type used for comparison.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_TransformEqualityComparer_1">TransformEqualityComparer(T) Class</a><br /><a href="N_GSF">GSF Namespace</a><br />