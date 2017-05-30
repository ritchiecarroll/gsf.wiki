# RootQueryRestrictionAttribute.FilterExpression Field
 

Defines filter SQL expression for restriction as a composite format string - does not include WHERE. When escaping is needed for field names, use standard ANSI quotes.

**Namespace:**&nbsp;<a href="N_GSF_Data_Model">GSF.Data.Model</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public readonly <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> FilterExpression
```

**VB**<br />
``` VB
Public ReadOnly FilterExpression As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
```

**C++**<br />
``` C++
public:
initonly <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ FilterExpression
```

**F#**<br />
``` F#
val FilterExpression: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>
```

**JavaScript**<br />
``` JavaScript
var FilterExpression
```


#### Field Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>

## Remarks

Each indexed parameter, e.g., "{0}", in the composite format string will be converted into query parameters where each of the corresponding values in the <a href="F_GSF_Data_Model_RootQueryRestrictionAttribute_Parameters">Parameters</a> collection will be applied as <a href="http://msdn2.microsoft.com/en-us/library/28s0y1ca" target="_blank">IDbDataParameter</a> values to an executed <a href="http://msdn2.microsoft.com/en-us/library/bt2afddc" target="_blank">IDbCommand</a> query.

If needed, field names that are escaped with standard ANSI quotes in the filter expression will be updated to reflect what is defined in the user model.


## See Also


#### Reference
<a href="T_GSF_Data_Model_RootQueryRestrictionAttribute">RootQueryRestrictionAttribute Class</a><br /><a href="N_GSF_Data_Model">GSF.Data.Model Namespace</a><br />