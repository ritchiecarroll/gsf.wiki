# BinaryImageParserBase.Seek Method 
 

The parser is designed as a write only stream, so this method is not implemented.

**Namespace:**&nbsp;<a href="N_GSF_Parsing">GSF.Parsing</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>.Never)]
public override <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long</a> Seek(
	<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long</a> offset,
	<a href="http://msdn2.microsoft.com/en-us/library/883dhyx0" target="_blank">SeekOrigin</a> origin
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>.Never)>
Public Overrides Function Seek ( 
	offset As <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Long</a>,
	origin As <a href="http://msdn2.microsoft.com/en-us/library/883dhyx0" target="_blank">SeekOrigin</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Long</a>
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>::Never)]
virtual <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long long</a> Seek(
	<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long long</a> offset, 
	<a href="http://msdn2.microsoft.com/en-us/library/883dhyx0" target="_blank">SeekOrigin</a> origin
) override
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>.Never)>]
abstract Seek : 
        offset : <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">int64</a> * 
        origin : <a href="http://msdn2.microsoft.com/en-us/library/883dhyx0" target="_blank">SeekOrigin</a> -> <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">int64</a> 
[<<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>.Never)>]
override Seek : 
        offset : <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">int64</a> * 
        origin : <a href="http://msdn2.microsoft.com/en-us/library/883dhyx0" target="_blank">SeekOrigin</a> -> <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">int64</a> 
```

**JavaScript**<br />
``` JavaScript
function Seek(offset, origin);
```


#### Parameters
&nbsp;<dl><dt>offset</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">System.Int64</a><br />A <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Int64</a> value for the offset.</dd><dt>origin</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/883dhyx0" target="_blank">System.IO.SeekOrigin</a><br />A <a href="http://msdn2.microsoft.com/en-us/library/883dhyx0" target="_blank">SeekOrigin</a>.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Int64</a><br />Returns a <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Int64</a> value indicating the point that was sought.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/6byb74h9" target="_blank">NotImplementedException</a></td><td>WriteOnly stream has no position.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Parsing_BinaryImageParserBase">BinaryImageParserBase Class</a><br /><a href="N_GSF_Parsing">GSF.Parsing Namespace</a><br />