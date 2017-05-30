# CustomConfigurationEditorAttribute Constructor (Type, String)
 

Creates a new instance of the <a href="T_GSF_TimeSeries_Adapters_CustomConfigurationEditorAttribute">CustomConfigurationEditorAttribute</a> class.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public CustomConfigurationEditorAttribute(
	<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> editorType,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> connectionString = null
)
```

**VB**<br />
``` VB
Public Sub New ( 
	editorType As <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>,
	Optional connectionString As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> = Nothing
)
```

**C++**<br />
``` C++
public:
CustomConfigurationEditorAttribute(
	<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>^ editorType, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ connectionString = nullptr
)
```

**F#**<br />
``` F#
new : 
        editorType : <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> * 
        ?connectionString : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> 
(* Defaults:
        let _connectionString = defaultArg connectionString null
*)
-> CustomConfigurationEditorAttribute
```

**JavaScript**<br />
``` JavaScript
GSF.TimeSeries.Adapters.CustomConfigurationEditorAttribute = function(editorType, connectionString);
```


#### Parameters
&nbsp;<dl><dt>editorType</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">System.Type</a><br />The type of the editor.</dd><dt>connectionString (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The connection string for the custom configuration screen.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Adapters_CustomConfigurationEditorAttribute">CustomConfigurationEditorAttribute Class</a><br /><a href="Overload_GSF_TimeSeries_Adapters_CustomConfigurationEditorAttribute__ctor">CustomConfigurationEditorAttribute Overload</a><br /><a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters Namespace</a><br />