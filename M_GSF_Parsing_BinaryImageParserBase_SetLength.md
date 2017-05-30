# BinaryImageParserBase.SetLength Method 
 

The parser is designed as a write only stream, so this method is not implemented.

**Namespace:**&nbsp;<a href="N_GSF_Parsing">GSF.Parsing</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>.Never)]
public override void SetLength(
	<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long</a> value
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>.Never)>
Public Overrides Sub SetLength ( 
	value As <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Long</a>
)
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>::Never)]
virtual void SetLength(
	<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long long</a> value
) override
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>.Never)>]
abstract SetLength : 
        value : <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">int64</a> -> unit 
[<<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>.Never)>]
override SetLength : 
        value : <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">int64</a> -> unit 
```

**JavaScript**<br />
``` JavaScript
function SetLength(value);
```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">System.Int64</a><br />A <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Int64</a> value.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/6byb74h9" target="_blank">NotImplementedException</a></td><td>WriteOnly stream has no length.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Parsing_BinaryImageParserBase">BinaryImageParserBase Class</a><br /><a href="N_GSF_Parsing">GSF.Parsing Namespace</a><br />