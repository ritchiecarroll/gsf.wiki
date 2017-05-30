# AdoDataConnection.ToDataProviderString Method 
 

Generates a data provider string for the given connection type and adapter type.

**Namespace:**&nbsp;<a href="N_GSF_Data">GSF.Data</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> ToDataProviderString(
	<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> connectionType,
	<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> adapterType
)
```

**VB**<br />
``` VB
Public Shared Function ToDataProviderString ( 
	connectionType As <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>,
	adapterType As <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ ToDataProviderString(
	<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>^ connectionType, 
	<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>^ adapterType
)
```

**F#**<br />
``` F#
static member ToDataProviderString : 
        connectionType : <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> * 
        adapterType : <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> -> <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Data.AdoDataConnection.ToDataProviderString = function(connectionType, adapterType);
```


#### Parameters
&nbsp;<dl><dt>connectionType</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">System.Type</a><br />The type used to establish a connection to the database.</dd><dt>adapterType</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">System.Type</a><br />The type used to load data from the database into a data table.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />\[Missing <returns> documentation for "M:GSF.Data.AdoDataConnection.ToDataProviderString(System.Type,System.Type)"\]

## See Also


#### Reference
<a href="T_GSF_Data_AdoDataConnection">AdoDataConnection Class</a><br /><a href="N_GSF_Data">GSF.Data Namespace</a><br />