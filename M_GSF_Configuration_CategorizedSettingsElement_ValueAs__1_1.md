# CategorizedSettingsElement.ValueAs(*T*) Method (*T*)
 

Gets the setting value as the specified type.

**Namespace:**&nbsp;<a href="N_GSF_Configuration">GSF.Configuration</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public T ValueAs<T>(
	T defaultValue
)

```

**VB**<br />
``` VB
Public Function ValueAs(Of T) ( 
	defaultValue As T
) As T
```

**C++**<br />
``` C++
public:
generic<typename T>
T ValueAs(
	T defaultValue
)
```

**F#**<br />
``` F#
member ValueAs : 
        defaultValue : 'T -> 'T 

```

**JavaScript**<br />
``` JavaScript

```


#### Parameters
&nbsp;<dl><dt>defaultValue</dt><dd>Type: *T*<br />The default value to return if the setting value is empty.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>Type to which the setting value is to be converted.</dd></dl>

#### Return Value
Type: *T*<br />The type-coerced value of the setting.

## Remarks
If this function fails to properly coerce value to specified type, the default value is returned.

## See Also


#### Reference
<a href="T_GSF_Configuration_CategorizedSettingsElement">CategorizedSettingsElement Class</a><br /><a href="Overload_GSF_Configuration_CategorizedSettingsElement_ValueAs">ValueAs Overload</a><br /><a href="N_GSF_Configuration">GSF.Configuration Namespace</a><br />