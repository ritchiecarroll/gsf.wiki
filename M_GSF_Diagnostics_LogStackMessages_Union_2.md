# LogStackMessages.Union Method (String[])
 

returns the union of this instance and the specified list of key/value pairs. If the keys already exists. The new one replaces the existing one.

**Namespace:**&nbsp;<a href="N_GSF_Diagnostics">GSF.Diagnostics</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="T_GSF_Diagnostics_LogStackMessages">LogStackMessages</a> Union(
	params <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>[] keyValuePairs
)
```

**VB**<br />
``` VB
Public Function Union ( 
	ParamArray keyValuePairs As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>()
) As <a href="T_GSF_Diagnostics_LogStackMessages">LogStackMessages</a>
```

**C++**<br />
``` C++
public:
<a href="T_GSF_Diagnostics_LogStackMessages">LogStackMessages</a>^ Union(
	... array<<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^>^ keyValuePairs
)
```

**F#**<br />
``` F#
member Union : 
        keyValuePairs : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>[] -> <a href="T_GSF_Diagnostics_LogStackMessages">LogStackMessages</a> 

```

**JavaScript**<br />
``` JavaScript
function Union(... keyValuePairs);
```


#### Parameters
&nbsp;<dl><dt>keyValuePairs</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a>[]<br />Key/value pairs, e.g., key1, value1, key2, value2, ..., key(n), value(n).</dd></dl>

#### Return Value
Type: <a href="T_GSF_Diagnostics_LogStackMessages">LogStackMessages</a><br />\[Missing <returns> documentation for "M:GSF.Diagnostics.LogStackMessages.Union(System.String[])"\]

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>if Key or Value are null or whitespace.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Diagnostics_LogStackMessages">LogStackMessages Class</a><br /><a href="Overload_GSF_Diagnostics_LogStackMessages_Union">Union Overload</a><br /><a href="N_GSF_Diagnostics">GSF.Diagnostics Namespace</a><br />