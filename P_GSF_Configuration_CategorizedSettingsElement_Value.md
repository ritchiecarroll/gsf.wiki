# CategorizedSettingsElement.Value Property 
 

Gets or sets the value of the setting.

**Namespace:**&nbsp;<a href="N_GSF_Configuration">GSF.Configuration</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/k92ha214" target="_blank">ConfigurationPropertyAttribute</a>("value", IsRequired = true, DefaultValue = "")]
public <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> Value { get; set; }
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/k92ha214" target="_blank">ConfigurationPropertyAttribute</a>("value", IsRequired := true, DefaultValue := "")>
Public Property Value As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/k92ha214" target="_blank">ConfigurationPropertyAttribute</a>(L"value", IsRequired = true, DefaultValue = L"")]
property <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ Value {
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ value);
}
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/k92ha214" target="_blank">ConfigurationPropertyAttribute</a>("value", IsRequired = true, DefaultValue = "")>]
member Value : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_Value();
function set_Value(value);
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />The value of the setting.

## Remarks
Value can reference the value of another setting using <b>Eval([Section].[Setting])</b> syntax or the value of a known .NET type's static member (field, non-indexed property or parameterless method) using <b>Eval([Type].[Member])</b> syntax as shown in the example below: 
```
<?xml version="1.0"?>
<configuration>
  <configSections>
    <section name="categorizedSettings" type="GSF.Configuration.CategorizedSettingsSection, GSF.Core" />
  </configSections>
  <categorizedSettings>
    <database>
      <add name="SettingsTable" value="dbo.Settings" description="Table that contains the settings." 
        encrypted="false" />
      <add name="AdminEmail" value="SELECT * FROM Eval(Database.SettingsTable) WHERE Name = 'AdminEmail'" 
        description="Email address of the administrator." encrypted="false" />
      <add name="AuditQuery" value="SELECT * FROM dbo.Log WHERE EntryTime < 'Eval(System.DateTime.UtcNow)'" 
        description="Query for retrieving audit records." encrypted="false" />
    </database>
  </categorizedSettings>
</configuration>
```


## See Also


#### Reference
<a href="T_GSF_Configuration_CategorizedSettingsElement">CategorizedSettingsElement Class</a><br /><a href="N_GSF_Configuration">GSF.Configuration Namespace</a><br />