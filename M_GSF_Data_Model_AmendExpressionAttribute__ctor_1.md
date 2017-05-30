# AmendExpressionAttribute Constructor (String, DatabaseType)
 

Creates a new <a href="T_GSF_Data_Model_AmendExpressionAttribute">AmendExpressionAttribute</a> that will request application of *amendmentText* for the specified *targetDatabaseType*.

**Namespace:**&nbsp;<a href="N_GSF_Data_Model">GSF.Data.Model</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public AmendExpressionAttribute(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> amendmentText,
	<a href="T_GSF_Data_DatabaseType">DatabaseType</a> targetDatabaseType
)
```

**VB**<br />
``` VB
Public Sub New ( 
	amendmentText As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	targetDatabaseType As <a href="T_GSF_Data_DatabaseType">DatabaseType</a>
)
```

**C++**<br />
``` C++
public:
AmendExpressionAttribute(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ amendmentText, 
	<a href="T_GSF_Data_DatabaseType">DatabaseType</a> targetDatabaseType
)
```

**F#**<br />
``` F#
new : 
        amendmentText : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        targetDatabaseType : <a href="T_GSF_Data_DatabaseType">DatabaseType</a> -> AmendExpressionAttribute
```

**JavaScript**<br />
``` JavaScript
GSF.Data.Model.AmendExpressionAttribute = function(amendmentText, targetDatabaseType);
```


#### Parameters
&nbsp;<dl><dt>amendmentText</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Amendment text to apply.</dd><dt>targetDatabaseType</dt><dd>Type: <a href="T_GSF_Data_DatabaseType">GSF.Data.DatabaseType</a><br />Target <a href="T_GSF_Data_DatabaseType">DatabaseType</a> for amendment text.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Data_Model_AmendExpressionAttribute">AmendExpressionAttribute Class</a><br /><a href="Overload_GSF_Data_Model_AmendExpressionAttribute__ctor">AmendExpressionAttribute Overload</a><br /><a href="N_GSF_Data_Model">GSF.Data.Model Namespace</a><br />