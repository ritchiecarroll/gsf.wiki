# ConnectionStringParser(*TParameterAttribute*, *TNestedSettingsAttribute*).ComposeConnectionString Method 
 

Serializes the given *settingsObject* into a connection string.

**Namespace:**&nbsp;<a href="N_GSF_Configuration">GSF.Configuration</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public override <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> ComposeConnectionString(
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> settingsObject
)
```

**VB**<br />
``` VB
Public Overrides Function ComposeConnectionString ( 
	settingsObject As <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
```

**C++**<br />
``` C++
public:
virtual <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ ComposeConnectionString(
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^ settingsObject
) override
```

**F#**<br />
``` F#
abstract ComposeConnectionString : 
        settingsObject : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> -> <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> 
override ComposeConnectionString : 
        settingsObject : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> -> <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> 
```

**JavaScript**<br />
``` JavaScript
function ComposeConnectionString(settingsObject);
```


#### Parameters
&nbsp;<dl><dt>settingsObject</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />The object whose properties are to be serialized.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />A connection string containing the serialized properties.

## See Also


#### Reference
<a href="T_GSF_Configuration_ConnectionStringParser_2">ConnectionStringParser(TParameterAttribute, TNestedSettingsAttribute) Class</a><br /><a href="N_GSF_Configuration">GSF.Configuration Namespace</a><br />