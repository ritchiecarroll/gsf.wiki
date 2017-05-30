# AdoDataConnection.ParameterizedQueryString Method 
 

Creates a parameterized query string for the underlying database type based on the given format string and parameter names.

**Namespace:**&nbsp;<a href="N_GSF_Data">GSF.Data</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> ParameterizedQueryString(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> format,
	params <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>[] parameterNames
)
```

**VB**<br />
``` VB
Public Function ParameterizedQueryString ( 
	format As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	ParamArray parameterNames As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>()
) As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
```

**C++**<br />
``` C++
public:
<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ ParameterizedQueryString(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ format, 
	... array<<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^>^ parameterNames
)
```

**F#**<br />
``` F#
member ParameterizedQueryString : 
        format : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        parameterNames : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>[] -> <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> 

```

**JavaScript**<br />
``` JavaScript
function ParameterizedQueryString(format, ... parameterNames);
```


#### Parameters
&nbsp;<dl><dt>format</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />A composite format string.</dd><dt>parameterNames</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a>[]<br />A string array that contains zero or more parameter names to format.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />A parameterized query string based on the given format and parameter names.

## See Also


#### Reference
<a href="T_GSF_Data_AdoDataConnection">AdoDataConnection Class</a><br /><a href="N_GSF_Data">GSF.Data Namespace</a><br />