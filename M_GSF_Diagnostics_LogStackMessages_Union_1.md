# LogStackMessages.Union Method (String, String)
 

returns the union of this instance and the specified key/value. If the key already exists. The new one replaces the existing one.

**Namespace:**&nbsp;<a href="N_GSF_Diagnostics">GSF.Diagnostics</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="T_GSF_Diagnostics_LogStackMessages">LogStackMessages</a> Union(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> key,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> value
)
```

**VB**<br />
``` VB
Public Function Union ( 
	key As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	value As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
) As <a href="T_GSF_Diagnostics_LogStackMessages">LogStackMessages</a>
```

**C++**<br />
``` C++
public:
<a href="T_GSF_Diagnostics_LogStackMessages">LogStackMessages</a>^ Union(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ key, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ value
)
```

**F#**<br />
``` F#
member Union : 
        key : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        value : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> <a href="T_GSF_Diagnostics_LogStackMessages">LogStackMessages</a> 

```

**JavaScript**<br />
``` JavaScript
function Union(key, value);
```


#### Parameters
&nbsp;<dl><dt>key</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />a key</dd><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />a value</dd></dl>

#### Return Value
Type: <a href="T_GSF_Diagnostics_LogStackMessages">LogStackMessages</a><br />\[Missing <returns> documentation for "M:GSF.Diagnostics.LogStackMessages.Union(System.String,System.String)"\]

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>if Key or Value are null or whitespace.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Diagnostics_LogStackMessages">LogStackMessages Class</a><br /><a href="Overload_GSF_Diagnostics_LogStackMessages_Union">Union Overload</a><br /><a href="N_GSF_Diagnostics">GSF.Diagnostics Namespace</a><br />