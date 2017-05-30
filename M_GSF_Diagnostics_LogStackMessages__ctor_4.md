# LogStackMessages Constructor (String[])
 

Creates a new stack message from the provided list of key/value pairs.

**Namespace:**&nbsp;<a href="N_GSF_Diagnostics">GSF.Diagnostics</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public LogStackMessages(
	params <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>[] keyValuePairs
)
```

**VB**<br />
``` VB
Public Sub New ( 
	ParamArray keyValuePairs As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>()
)
```

**C++**<br />
``` C++
public:
LogStackMessages(
	... array<<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^>^ keyValuePairs
)
```

**F#**<br />
``` F#
new : 
        keyValuePairs : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>[] -> LogStackMessages
```

**JavaScript**<br />
``` JavaScript
GSF.Diagnostics.LogStackMessages = function(... keyValuePairs);
```


#### Parameters
&nbsp;<dl><dt>keyValuePairs</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a>[]<br />Key/value pairs, e.g., key1, value1, key2, value2, ..., key(n), value(n).</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Diagnostics_LogStackMessages">LogStackMessages Class</a><br /><a href="Overload_GSF_Diagnostics_LogStackMessages__ctor">LogStackMessages Overload</a><br /><a href="N_GSF_Diagnostics">GSF.Diagnostics Namespace</a><br />