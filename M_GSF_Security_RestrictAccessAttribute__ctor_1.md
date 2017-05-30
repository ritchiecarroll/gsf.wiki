# RestrictAccessAttribute Constructor (String[])
 

Initializes a new instance of the <a href="T_GSF_Security_RestrictAccessAttribute">RestrictAccessAttribute</a> class.

**Namespace:**&nbsp;<a href="N_GSF_Security">GSF.Security</a><br />**Assembly:**&nbsp;GSF.Security (in GSF.Security.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public RestrictAccessAttribute(
	params <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>[] roles
)
```

**VB**<br />
``` VB
Public Sub New ( 
	ParamArray roles As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>()
)
```

**C++**<br />
``` C++
public:
RestrictAccessAttribute(
	... array<<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^>^ roles
)
```

**F#**<br />
``` F#
new : 
        roles : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>[] -> RestrictAccessAttribute
```

**JavaScript**<br />
``` JavaScript
GSF.Security.RestrictAccessAttribute = function(... roles);
```


#### Parameters
&nbsp;<dl><dt>roles</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a>[]<br />List of either roles the current thread principal must have in order to have access.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Security_RestrictAccessAttribute">RestrictAccessAttribute Class</a><br /><a href="Overload_GSF_Security_RestrictAccessAttribute__ctor">RestrictAccessAttribute Overload</a><br /><a href="N_GSF_Security">GSF.Security Namespace</a><br />