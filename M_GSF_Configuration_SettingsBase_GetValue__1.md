# SettingsBase.GetValue(*T*) Method (String)
 

Gets the application's configuration file setting converted to the given type.

**Namespace:**&nbsp;<a href="N_GSF_Configuration">GSF.Configuration</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public T GetValue<T>(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> name
)

```

**VB**<br />
``` VB
Public Function GetValue(Of T) ( 
	name As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
) As T
```

**C++**<br />
``` C++
public:
generic<typename T>
T GetValue(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ name
)
```

**F#**<br />
``` F#
member GetValue : 
        name : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> 'T 

```

**JavaScript**<br />
``` JavaScript

```


#### Parameters
&nbsp;<dl><dt>name</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Field or property name.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>Type to use for setting conversion.</dd></dl>

#### Return Value
Type: *T*<br />Value of specified configuration file setting converted to the given type.

## See Also


#### Reference
<a href="T_GSF_Configuration_SettingsBase">SettingsBase Class</a><br /><a href="Overload_GSF_Configuration_SettingsBase_GetValue">GetValue Overload</a><br /><a href="N_GSF_Configuration">GSF.Configuration Namespace</a><br />