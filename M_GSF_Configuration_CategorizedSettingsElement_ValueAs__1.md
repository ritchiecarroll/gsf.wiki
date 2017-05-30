# CategorizedSettingsElement.ValueAs(*T*) Method 
 

Gets the setting value as the specified type.

**Namespace:**&nbsp;<a href="N_GSF_Configuration">GSF.Configuration</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public T ValueAs<T>()

```

**VB**<br />
``` VB
Public Function ValueAs(Of T) As T
```

**C++**<br />
``` C++
public:
generic<typename T>
T ValueAs()
```

**F#**<br />
``` F#
member ValueAs : unit -> 'T 

```

**JavaScript**<br />
``` JavaScript

```


#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>Type to which the setting value is to be converted.</dd></dl>

#### Return Value
Type: *T*<br />The type-coerced value of the setting.

## Remarks
If this function fails to properly coerce value to specified type, the default value is returned.

## See Also


#### Reference
<a href="T_GSF_Configuration_CategorizedSettingsElement">CategorizedSettingsElement Class</a><br /><a href="Overload_GSF_Configuration_CategorizedSettingsElement_ValueAs">ValueAs Overload</a><br /><a href="N_GSF_Configuration">GSF.Configuration Namespace</a><br />