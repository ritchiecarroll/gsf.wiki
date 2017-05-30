# DataListener.ID Property 
 

Gets or sets the alpha-numeric identifier of the <a href="T_GSF_Historian_DataListener">DataListener</a>.

**Namespace:**&nbsp;<a href="N_GSF_Historian">GSF.Historian</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>("Default")]
public <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> ID { get; set; }
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>("Default")>
Public Property ID As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>(L"Default")]
property <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ ID {
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ value);
}
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>("Default")>]
member ID : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_ID();
function set_ID(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>The value being assigned is a null or empty string.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Historian_DataListener">DataListener Class</a><br /><a href="N_GSF_Historian">GSF.Historian Namespace</a><br />