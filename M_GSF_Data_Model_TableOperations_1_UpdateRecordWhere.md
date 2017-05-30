# TableOperations(*T*).UpdateRecordWhere Method (DataRow, String, Object[])
 

Updates the database with the specified *row* referenced by the specified SQL filter expression and parameters, any model properties marked with <a href="T_GSF_ComponentModel_UpdateValueExpressionAttribute">UpdateValueExpressionAttribute</a> will be evaluated any applied before the record is provided to the data source.

**Namespace:**&nbsp;<a href="N_GSF_Data_Model">GSF.Data.Model</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> UpdateRecordWhere(
	<a href="http://msdn2.microsoft.com/en-us/library/7f2d84ta" target="_blank">DataRow</a> row,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> filterExpression,
	params <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>[] parameters
)
```

**VB**<br />
``` VB
Public Function UpdateRecordWhere ( 
	row As <a href="http://msdn2.microsoft.com/en-us/library/7f2d84ta" target="_blank">DataRow</a>,
	filterExpression As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	ParamArray parameters As <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>()
) As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
```

**C++**<br />
``` C++
public:
virtual <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> UpdateRecordWhere(
	<a href="http://msdn2.microsoft.com/en-us/library/7f2d84ta" target="_blank">DataRow</a>^ row, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ filterExpression, 
	... array<<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^>^ parameters
) sealed
```

**F#**<br />
``` F#
abstract UpdateRecordWhere : 
        row : <a href="http://msdn2.microsoft.com/en-us/library/7f2d84ta" target="_blank">DataRow</a> * 
        filterExpression : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        parameters : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>[] -> <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> 
override UpdateRecordWhere : 
        row : <a href="http://msdn2.microsoft.com/en-us/library/7f2d84ta" target="_blank">DataRow</a> * 
        filterExpression : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        parameters : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>[] -> <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> 
```

**JavaScript**<br />
``` JavaScript
function UpdateRecordWhere(row, filterExpression, ... parameters);
```


#### Parameters
&nbsp;<dl><dt>row</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/7f2d84ta" target="_blank">System.Data.DataRow</a><br /><a href="http://msdn2.microsoft.com/en-us/library/7f2d84ta" target="_blank">DataRow</a> of queried data to be updated.</dd><dt>filterExpression</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Filter SQL expression for restriction as a composite format string - does not include WHERE. When escaping is needed for field names, use standard ANSI quotes.</dd><dt>parameters</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a>[]<br />Restriction parameter values.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />Number of rows affected.

#### Implements
<a href="M_GSF_Data_Model_ITableOperations_UpdateRecordWhere">ITableOperations.UpdateRecordWhere(DataRow, String, Object[])</a><br />

## Remarks

Record restriction is only used for custom update expressions or in cases where modeled table has no defined primary keys.

Each indexed parameter, e.g., "{0}", in the composite format *filterExpression* will be converted into query parameters where each of the corresponding values in the *parameters* collection will be applied as <a href="http://msdn2.microsoft.com/en-us/library/28s0y1ca" target="_blank">IDbDataParameter</a> values to an executed <a href="http://msdn2.microsoft.com/en-us/library/bt2afddc" target="_blank">IDbCommand</a> query.

If needed, field names that are escaped with standard ANSI quotes in the filter expression will be updated to reflect what is defined in the user model.

This is a convenience call to <a href="M_GSF_Data_Model_TableOperations_1_UpdateRecord">UpdateRecord(DataRow, RecordRestriction)</a>.


## See Also


#### Reference
<a href="T_GSF_Data_Model_TableOperations_1">TableOperations(T) Class</a><br /><a href="Overload_GSF_Data_Model_TableOperations_1_UpdateRecordWhere">UpdateRecordWhere Overload</a><br /><a href="N_GSF_Data_Model">GSF.Data.Model Namespace</a><br />