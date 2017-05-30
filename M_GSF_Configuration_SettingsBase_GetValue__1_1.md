# SettingsBase.GetValue(*T*) Method (String, *T*)
 

Copies the specified application setting into the given value.

**Namespace:**&nbsp;<a href="N_GSF_Configuration">GSF.Configuration</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void GetValue<T>(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> name,
	out T value
)

```

**VB**<br />
``` VB
Public Sub GetValue(Of T) ( 
	name As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	<<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>> ByRef value As T
)
```

**C++**<br />
``` C++
public:
generic<typename T>
void GetValue(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ name, 
	[<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>] T% value
)
```

**F#**<br />
``` F#
member GetValue : 
        name : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        value : 'T byref -> unit 

```

**JavaScript**<br />
``` JavaScript

```


#### Parameters
&nbsp;<dl><dt>name</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Field or property name.</dd><dt>value</dt><dd>Type: *T*<br />Setting value.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>Type to use for setting conversion.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Configuration_SettingsBase">SettingsBase Class</a><br /><a href="Overload_GSF_Configuration_SettingsBase_GetValue">GetValue Overload</a><br /><a href="N_GSF_Configuration">GSF.Configuration Namespace</a><br />