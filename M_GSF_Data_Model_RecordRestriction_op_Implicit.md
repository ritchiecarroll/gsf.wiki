# RecordRestriction&nbsp;Implicit Conversion (String to RecordRestriction)
 

Implicitly converts a <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> based filter expression into a <a href="T_GSF_Data_Model_RecordRestriction">RecordRestriction</a>.

**Namespace:**&nbsp;<a href="N_GSF_Data_Model">GSF.Data.Model</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static implicit operator <a href="T_GSF_Data_Model_RecordRestriction">RecordRestriction</a> (
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> value
)
```

**VB**<br />
``` VB
Public Shared Widening Operator CType ( 
	value As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
) As <a href="T_GSF_Data_Model_RecordRestriction">RecordRestriction</a>
```

**C++**<br />
``` C++
static implicit operator <a href="T_GSF_Data_Model_RecordRestriction">RecordRestriction</a>^ (
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ value
)
```

**F#**<br />
``` F#

```

**JavaScript**<br />
``` JavaScript

```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Operand.</dd></dl>

#### Return Value
Type: <a href="T_GSF_Data_Model_RecordRestriction">RecordRestriction</a><br />Record operation representing the specified filter expression.

## See Also


#### Reference
<a href="T_GSF_Data_Model_RecordRestriction">RecordRestriction Class</a><br /><a href="N_GSF_Data_Model">GSF.Data.Model Namespace</a><br />