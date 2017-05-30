# LittleBinaryValue.ConvertToType Method 
 

Returns a <a href="T_GSF_LittleBinaryValue">LittleBinaryValue</a> representation of source value converted to specified <a href="http://msdn2.microsoft.com/en-us/library/9z1bfk9y" target="_blank">TypeCode</a>.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="T_GSF_LittleBinaryValue">LittleBinaryValue</a> ConvertToType(
	<a href="http://msdn2.microsoft.com/en-us/library/9z1bfk9y" target="_blank">TypeCode</a> typeCode
)
```

**VB**<br />
``` VB
Public Function ConvertToType ( 
	typeCode As <a href="http://msdn2.microsoft.com/en-us/library/9z1bfk9y" target="_blank">TypeCode</a>
) As <a href="T_GSF_LittleBinaryValue">LittleBinaryValue</a>
```

**C++**<br />
``` C++
public:
<a href="T_GSF_LittleBinaryValue">LittleBinaryValue</a>^ ConvertToType(
	<a href="http://msdn2.microsoft.com/en-us/library/9z1bfk9y" target="_blank">TypeCode</a> typeCode
)
```

**F#**<br />
``` F#
member ConvertToType : 
        typeCode : <a href="http://msdn2.microsoft.com/en-us/library/9z1bfk9y" target="_blank">TypeCode</a> -> <a href="T_GSF_LittleBinaryValue">LittleBinaryValue</a> 

```

**JavaScript**<br />
``` JavaScript
function ConvertToType(typeCode);
```


#### Parameters
&nbsp;<dl><dt>typeCode</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9z1bfk9y" target="_blank">System.TypeCode</a><br />Desired <a href="http://msdn2.microsoft.com/en-us/library/9z1bfk9y" target="_blank">TypeCode</a> for destination value.</dd></dl>

#### Return Value
Type: <a href="T_GSF_LittleBinaryValue">LittleBinaryValue</a><br />A <a href="T_GSF_LittleBinaryValue">LittleBinaryValue</a> representation of source value converted to specified <a href="http://msdn2.microsoft.com/en-us/library/9z1bfk9y" target="_blank">TypeCode</a>.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/2asft85a" target="_blank">InvalidOperationException</a></td><td>Unable to convert binary value to specified type.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_LittleBinaryValue">LittleBinaryValue Class</a><br /><a href="N_GSF">GSF Namespace</a><br />