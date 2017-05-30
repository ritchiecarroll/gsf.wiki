# ConnectionStringParser.ConvertToPropertyType Method 
 

Converts the given string value to the type of the given property.

**Namespace:**&nbsp;<a href="N_GSF_Configuration">GSF.Configuration</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> ConvertToPropertyType(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> value,
	<a href="T_GSF_Configuration_ConnectionStringParser_ConnectionStringProperty">ConnectionStringParser.ConnectionStringProperty</a> property
)
```

**VB**<br />
``` VB
Protected Overridable Function ConvertToPropertyType ( 
	value As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	property As <a href="T_GSF_Configuration_ConnectionStringParser_ConnectionStringProperty">ConnectionStringParser.ConnectionStringProperty</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>
```

**C++**<br />
``` C++
protected:
virtual <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^ ConvertToPropertyType(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ value, 
	<a href="T_GSF_Configuration_ConnectionStringParser_ConnectionStringProperty">ConnectionStringParser.ConnectionStringProperty</a>^ property
)
```

**F#**<br />
``` F#
abstract ConvertToPropertyType : 
        value : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        property : <a href="T_GSF_Configuration_ConnectionStringParser_ConnectionStringProperty">ConnectionStringParser.ConnectionStringProperty</a> -> <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> 
override ConvertToPropertyType : 
        value : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        property : <a href="T_GSF_Configuration_ConnectionStringParser_ConnectionStringProperty">ConnectionStringParser.ConnectionStringProperty</a> -> <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> 
```

**JavaScript**<br />
``` JavaScript
function ConvertToPropertyType(value, property);
```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The string value to be converted.</dd><dt>property</dt><dd>Type: <a href="T_GSF_Configuration_ConnectionStringParser_ConnectionStringProperty">GSF.Configuration.ConnectionStringParser.ConnectionStringProperty</a><br />The property used to determine what type to convert to.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a><br />The given string converted to the type of the given property.

## See Also


#### Reference
<a href="T_GSF_Configuration_ConnectionStringParser">ConnectionStringParser Class</a><br /><a href="N_GSF_Configuration">GSF.Configuration Namespace</a><br />