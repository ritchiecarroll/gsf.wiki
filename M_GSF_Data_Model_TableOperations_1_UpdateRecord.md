# TableOperations(*T*).UpdateRecord Method (DataRow, RecordRestriction)
 

Updates the database with the specified *row*, any model properties marked with <a href="T_GSF_ComponentModel_UpdateValueExpressionAttribute">UpdateValueExpressionAttribute</a> will be evaluated any applied before the record is provided to the data source.

**Namespace:**&nbsp;<a href="N_GSF_Data_Model">GSF.Data.Model</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> UpdateRecord(
	<a href="http://msdn2.microsoft.com/en-us/library/7f2d84ta" target="_blank">DataRow</a> row,
	<a href="T_GSF_Data_Model_RecordRestriction">RecordRestriction</a> restriction = null
)
```

**VB**<br />
``` VB
Public Function UpdateRecord ( 
	row As <a href="http://msdn2.microsoft.com/en-us/library/7f2d84ta" target="_blank">DataRow</a>,
	Optional restriction As <a href="T_GSF_Data_Model_RecordRestriction">RecordRestriction</a> = Nothing
) As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
```

**C++**<br />
``` C++
public:
virtual <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> UpdateRecord(
	<a href="http://msdn2.microsoft.com/en-us/library/7f2d84ta" target="_blank">DataRow</a>^ row, 
	<a href="T_GSF_Data_Model_RecordRestriction">RecordRestriction</a>^ restriction = nullptr
) sealed
```

**F#**<br />
``` F#
abstract UpdateRecord : 
        row : <a href="http://msdn2.microsoft.com/en-us/library/7f2d84ta" target="_blank">DataRow</a> * 
        ?restriction : <a href="T_GSF_Data_Model_RecordRestriction">RecordRestriction</a> 
(* Defaults:
        let _restriction = defaultArg restriction null
*)
-> <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> 
override UpdateRecord : 
        row : <a href="http://msdn2.microsoft.com/en-us/library/7f2d84ta" target="_blank">DataRow</a> * 
        ?restriction : <a href="T_GSF_Data_Model_RecordRestriction">RecordRestriction</a> 
(* Defaults:
        let _restriction = defaultArg restriction null
*)
-> <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> 
```

**JavaScript**<br />
``` JavaScript
function UpdateRecord(row, restriction);
```


#### Parameters
&nbsp;<dl><dt>row</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/7f2d84ta" target="_blank">System.Data.DataRow</a><br /><a href="http://msdn2.microsoft.com/en-us/library/7f2d84ta" target="_blank">DataRow</a> of queried data to be updated.</dd><dt>restriction (Optional)</dt><dd>Type: <a href="T_GSF_Data_Model_RecordRestriction">GSF.Data.Model.RecordRestriction</a><br />Record restriction to apply, if any.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />Number of rows affected.

#### Implements
<a href="M_GSF_Data_Model_ITableOperations_UpdateRecord">ITableOperations.UpdateRecord(DataRow, RecordRestriction)</a><br />

## Remarks
Record restriction is only used for custom update expressions or in cases where modeled table has no defined primary keys.

## See Also


#### Reference
<a href="T_GSF_Data_Model_TableOperations_1">TableOperations(T) Class</a><br /><a href="Overload_GSF_Data_Model_TableOperations_1_UpdateRecord">UpdateRecord Overload</a><br /><a href="N_GSF_Data_Model">GSF.Data.Model Namespace</a><br />