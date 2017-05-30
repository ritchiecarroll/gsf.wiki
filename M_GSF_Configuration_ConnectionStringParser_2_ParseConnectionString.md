# ConnectionStringParser(*TParameterAttribute*, *TNestedSettingsAttribute*).ParseConnectionString Method 
 

Deserializes the connection string parameters into the given *settingsObject*.

**Namespace:**&nbsp;<a href="N_GSF_Configuration">GSF.Configuration</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public override void ParseConnectionString(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> connectionString,
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> settingsObject
)
```

**VB**<br />
``` VB
Public Overrides Sub ParseConnectionString ( 
	connectionString As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	settingsObject As <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>
)
```

**C++**<br />
``` C++
public:
virtual void ParseConnectionString(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ connectionString, 
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^ settingsObject
) override
```

**F#**<br />
``` F#
abstract ParseConnectionString : 
        connectionString : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        settingsObject : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> -> unit 
override ParseConnectionString : 
        connectionString : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        settingsObject : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> -> unit 
```

**JavaScript**<br />
``` JavaScript
function ParseConnectionString(connectionString, settingsObject);
```


#### Parameters
&nbsp;<dl><dt>connectionString</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The connection string to be parsed.</dd><dt>settingsObject</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />The object whose properties are to be populated with values from the connection string.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*settingsObject* is null.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>A required connection string parameter cannot be found in the connection string.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Configuration_ConnectionStringParser_2">ConnectionStringParser(TParameterAttribute, TNestedSettingsAttribute) Class</a><br /><a href="N_GSF_Configuration">GSF.Configuration Namespace</a><br />