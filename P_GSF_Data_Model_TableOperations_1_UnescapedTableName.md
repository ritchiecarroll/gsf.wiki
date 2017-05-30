# TableOperations(*T*).UnescapedTableName Property 
 

Gets the table name defined for the modeled table without any escape characters.

**Namespace:**&nbsp;<a href="N_GSF_Data_Model">GSF.Data.Model</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> UnescapedTableName { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property UnescapedTableName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
	Get
```

**C++**<br />
``` C++
public:
virtual property <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ UnescapedTableName {
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ get () sealed;
}
```

**F#**<br />
``` F#
abstract UnescapedTableName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> with get
override UnescapedTableName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> with get
```

**JavaScript**<br />
``` JavaScript
function get_UnescapedTableName();

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>

#### Implements
<a href="P_GSF_Data_Model_ITableOperations_UnescapedTableName">ITableOperations.UnescapedTableName</a><br />

## Remarks
A table name will only be escaped if the model requested escaping with the <a href="T_GSF_Data_Model_UseEscapedNameAttribute">UseEscapedNameAttribute</a>.

## See Also


#### Reference
<a href="T_GSF_Data_Model_TableOperations_1">TableOperations(T) Class</a><br /><a href="N_GSF_Data_Model">GSF.Data.Model Namespace</a><br />