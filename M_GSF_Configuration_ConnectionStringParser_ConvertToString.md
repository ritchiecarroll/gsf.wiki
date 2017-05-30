# ConnectionStringParser.ConvertToString Method 
 

Converts the given object to a string.

**Namespace:**&nbsp;<a href="N_GSF_Configuration">GSF.Configuration</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> ConvertToString(
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> obj,
	<a href="T_GSF_Configuration_ConnectionStringParser_ConnectionStringProperty">ConnectionStringParser.ConnectionStringProperty</a> property
)
```

**VB**<br />
``` VB
Protected Overridable Function ConvertToString ( 
	obj As <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>,
	property As <a href="T_GSF_Configuration_ConnectionStringParser_ConnectionStringProperty">ConnectionStringParser.ConnectionStringProperty</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
```

**C++**<br />
``` C++
protected:
virtual <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ ConvertToString(
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^ obj, 
	<a href="T_GSF_Configuration_ConnectionStringParser_ConnectionStringProperty">ConnectionStringParser.ConnectionStringProperty</a>^ property
)
```

**F#**<br />
``` F#
abstract ConvertToString : 
        obj : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> * 
        property : <a href="T_GSF_Configuration_ConnectionStringParser_ConnectionStringProperty">ConnectionStringParser.ConnectionStringProperty</a> -> <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> 
override ConvertToString : 
        obj : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> * 
        property : <a href="T_GSF_Configuration_ConnectionStringParser_ConnectionStringProperty">ConnectionStringParser.ConnectionStringProperty</a> -> <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> 
```

**JavaScript**<br />
``` JavaScript
function ConvertToString(obj, property);
```


#### Parameters
&nbsp;<dl><dt>obj</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />The object to be converted.</dd><dt>property</dt><dd>Type: <a href="T_GSF_Configuration_ConnectionStringParser_ConnectionStringProperty">GSF.Configuration.ConnectionStringParser.ConnectionStringProperty</a><br />The property which defines the type of the object.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />The object converted to a string.

## See Also


#### Reference
<a href="T_GSF_Configuration_ConnectionStringParser">ConnectionStringParser Class</a><br /><a href="N_GSF_Configuration">GSF.Configuration Namespace</a><br />