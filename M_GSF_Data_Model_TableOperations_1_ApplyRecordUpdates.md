# TableOperations(*T*).ApplyRecordUpdates Method 
 

Applies the update values on the specified modeled table *record* where any of the properties are marked with <a href="T_GSF_ComponentModel_UpdateValueExpressionAttribute">UpdateValueExpressionAttribute</a>.

**Namespace:**&nbsp;<a href="N_GSF_Data_Model">GSF.Data.Model</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void ApplyRecordUpdates(
	T record
)
```

**VB**<br />
``` VB
Public Sub ApplyRecordUpdates ( 
	record As T
)
```

**C++**<br />
``` C++
public:
void ApplyRecordUpdates(
	T record
)
```

**F#**<br />
``` F#
member ApplyRecordUpdates : 
        record : 'T -> unit 

```

**JavaScript**<br />
``` JavaScript
function ApplyRecordUpdates(record);
```


#### Parameters
&nbsp;<dl><dt>record</dt><dd>Type: <a href="T_GSF_Data_Model_TableOperations_1">*T*</a><br />Record to update.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Data_Model_TableOperations_1">TableOperations(T) Class</a><br /><a href="N_GSF_Data_Model">GSF.Data.Model Namespace</a><br />