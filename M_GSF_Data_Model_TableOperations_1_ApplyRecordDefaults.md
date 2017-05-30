# TableOperations(*T*).ApplyRecordDefaults Method 
 

Applies the default values on the specified modeled table *record* where any of the properties are marked with either <a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a> or <a href="T_GSF_ComponentModel_DefaultValueExpressionAttribute">DefaultValueExpressionAttribute</a>.

**Namespace:**&nbsp;<a href="N_GSF_Data_Model">GSF.Data.Model</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void ApplyRecordDefaults(
	T record
)
```

**VB**<br />
``` VB
Public Sub ApplyRecordDefaults ( 
	record As T
)
```

**C++**<br />
``` C++
public:
void ApplyRecordDefaults(
	T record
)
```

**F#**<br />
``` F#
member ApplyRecordDefaults : 
        record : 'T -> unit 

```

**JavaScript**<br />
``` JavaScript
function ApplyRecordDefaults(record);
```


#### Parameters
&nbsp;<dl><dt>record</dt><dd>Type: <a href="T_GSF_Data_Model_TableOperations_1">*T*</a><br />Record to update.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Data_Model_TableOperations_1">TableOperations(T) Class</a><br /><a href="N_GSF_Data_Model">GSF.Data.Model Namespace</a><br />