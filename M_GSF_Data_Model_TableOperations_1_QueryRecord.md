# TableOperations(*T*).QueryRecord Method (RecordRestriction)
 

Queries database and returns a single modeled table record for the specified *restriction*.

**Namespace:**&nbsp;<a href="N_GSF_Data_Model">GSF.Data.Model</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public T QueryRecord(
	<a href="T_GSF_Data_Model_RecordRestriction">RecordRestriction</a> restriction
)
```

**VB**<br />
``` VB
Public Function QueryRecord ( 
	restriction As <a href="T_GSF_Data_Model_RecordRestriction">RecordRestriction</a>
) As T
```

**C++**<br />
``` C++
public:
T QueryRecord(
	<a href="T_GSF_Data_Model_RecordRestriction">RecordRestriction</a>^ restriction
)
```

**F#**<br />
``` F#
member QueryRecord : 
        restriction : <a href="T_GSF_Data_Model_RecordRestriction">RecordRestriction</a> -> 'T 

```

**JavaScript**<br />
``` JavaScript
function QueryRecord(restriction);
```


#### Parameters
&nbsp;<dl><dt>restriction</dt><dd>Type: <a href="T_GSF_Data_Model_RecordRestriction">GSF.Data.Model.RecordRestriction</a><br />Record restriction to apply.</dd></dl>

#### Return Value
Type: <a href="T_GSF_Data_Model_TableOperations_1">*T*</a><br />A single modeled table record for the queried record.

## Remarks

If no record is found for specified *restriction*, `null` will be returned.

This is a convenience call to <a href="M_GSF_Data_Model_TableOperations_1_QueryRecords_1">QueryRecords(String, RecordRestriction, Int32)</a> specifying the <a href="T_GSF_Data_Model_RecordRestriction">RecordRestriction</a> parameter with a limit of 1 record.


## See Also


#### Reference
<a href="T_GSF_Data_Model_TableOperations_1">TableOperations(T) Class</a><br /><a href="Overload_GSF_Data_Model_TableOperations_1_QueryRecord">QueryRecord Overload</a><br /><a href="N_GSF_Data_Model">GSF.Data.Model Namespace</a><br />