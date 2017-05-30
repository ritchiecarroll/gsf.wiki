# TableOperations(*T*).QueryRecordCountWhere Method 
 

Gets the record count for the modeled table for the specified SQL filter expression and parameters.

**Namespace:**&nbsp;<a href="N_GSF_Data_Model">GSF.Data.Model</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> QueryRecordCountWhere(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> filterExpression,
	params <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>[] parameters
)
```

**VB**<br />
``` VB
Public Function QueryRecordCountWhere ( 
	filterExpression As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	ParamArray parameters As <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>()
) As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
```

**C++**<br />
``` C++
public:
virtual <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> QueryRecordCountWhere(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ filterExpression, 
	... array<<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^>^ parameters
) sealed
```

**F#**<br />
``` F#
abstract QueryRecordCountWhere : 
        filterExpression : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        parameters : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>[] -> <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> 
override QueryRecordCountWhere : 
        filterExpression : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        parameters : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>[] -> <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> 
```

**JavaScript**<br />
``` JavaScript
function QueryRecordCountWhere(filterExpression, ... parameters);
```


#### Parameters
&nbsp;<dl><dt>filterExpression</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Filter SQL expression for restriction as a composite format string - does not include WHERE. When escaping is needed for field names, use standard ANSI quotes.</dd><dt>parameters</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a>[]<br />Restriction parameter values.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />Record count for the modeled table for the specified parameters.

#### Implements
<a href="M_GSF_Data_Model_ITableOperations_QueryRecordCountWhere">ITableOperations.QueryRecordCountWhere(String, Object[])</a><br />

## Remarks

Each indexed parameter, e.g., "{0}", in the composite format *filterExpression* will be converted into query parameters where each of the corresponding values in the *parameters* collection will be applied as <a href="http://msdn2.microsoft.com/en-us/library/28s0y1ca" target="_blank">IDbDataParameter</a> values to an executed <a href="http://msdn2.microsoft.com/en-us/library/bt2afddc" target="_blank">IDbCommand</a> query.

If needed, field names that are escaped with standard ANSI quotes in the filter expression will be updated to reflect what is defined in the user model.

This is a convenience call to <a href="M_GSF_Data_Model_TableOperations_1_QueryRecordCount">QueryRecordCount(RecordRestriction)</a>.


## See Also


#### Reference
<a href="T_GSF_Data_Model_TableOperations_1">TableOperations(T) Class</a><br /><a href="N_GSF_Data_Model">GSF.Data.Model Namespace</a><br />