# TableOperations(*T*).QueryRecordCount Method (RecordRestriction)
 

Gets the record count for the specified *restriction* - or - total record count for the modeled table if *restriction* is `null`.

**Namespace:**&nbsp;<a href="N_GSF_Data_Model">GSF.Data.Model</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> QueryRecordCount(
	<a href="T_GSF_Data_Model_RecordRestriction">RecordRestriction</a> restriction = null
)
```

**VB**<br />
``` VB
Public Function QueryRecordCount ( 
	Optional restriction As <a href="T_GSF_Data_Model_RecordRestriction">RecordRestriction</a> = Nothing
) As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
```

**C++**<br />
``` C++
public:
virtual <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> QueryRecordCount(
	<a href="T_GSF_Data_Model_RecordRestriction">RecordRestriction</a>^ restriction = nullptr
) sealed
```

**F#**<br />
``` F#
abstract QueryRecordCount : 
        ?restriction : <a href="T_GSF_Data_Model_RecordRestriction">RecordRestriction</a> 
(* Defaults:
        let _restriction = defaultArg restriction null
*)
-> <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> 
override QueryRecordCount : 
        ?restriction : <a href="T_GSF_Data_Model_RecordRestriction">RecordRestriction</a> 
(* Defaults:
        let _restriction = defaultArg restriction null
*)
-> <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> 
```

**JavaScript**<br />
``` JavaScript
function QueryRecordCount(restriction);
```


#### Parameters
&nbsp;<dl><dt>restriction (Optional)</dt><dd>Type: <a href="T_GSF_Data_Model_RecordRestriction">GSF.Data.Model.RecordRestriction</a><br />Record restriction to apply, if any.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />Record count for the specified *restriction* - or - total record count for the modeled table if *restriction* is `null`.

#### Implements
<a href="M_GSF_Data_Model_ITableOperations_QueryRecordCount">ITableOperations.QueryRecordCount(RecordRestriction)</a><br />

## See Also


#### Reference
<a href="T_GSF_Data_Model_TableOperations_1">TableOperations(T) Class</a><br /><a href="Overload_GSF_Data_Model_TableOperations_1_QueryRecordCount">QueryRecordCount Overload</a><br /><a href="N_GSF_Data_Model">GSF.Data.Model Namespace</a><br />