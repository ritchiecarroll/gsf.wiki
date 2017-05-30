# DataSourceRecord.CreateDataSourceRecord Method 
 

Creates a new data source record from the given physical record if the physical record is of type data source. Returns null if it is not.

**Namespace:**&nbsp;<a href="N_GSF_PQDIF_Logical">GSF.PQDIF.Logical</a><br />**Assembly:**&nbsp;GSF.PQDIF (in GSF.PQDIF.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="T_GSF_PQDIF_Logical_DataSourceRecord">DataSourceRecord</a> CreateDataSourceRecord(
	<a href="T_GSF_PQDIF_Physical_Record">Record</a> physicalRecord
)
```

**VB**<br />
``` VB
Public Shared Function CreateDataSourceRecord ( 
	physicalRecord As <a href="T_GSF_PQDIF_Physical_Record">Record</a>
) As <a href="T_GSF_PQDIF_Logical_DataSourceRecord">DataSourceRecord</a>
```

**C++**<br />
``` C++
public:
static <a href="T_GSF_PQDIF_Logical_DataSourceRecord">DataSourceRecord</a>^ CreateDataSourceRecord(
	<a href="T_GSF_PQDIF_Physical_Record">Record</a>^ physicalRecord
)
```

**F#**<br />
``` F#
static member CreateDataSourceRecord : 
        physicalRecord : <a href="T_GSF_PQDIF_Physical_Record">Record</a> -> <a href="T_GSF_PQDIF_Logical_DataSourceRecord">DataSourceRecord</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.PQDIF.Logical.DataSourceRecord.CreateDataSourceRecord = function(physicalRecord);
```


#### Parameters
&nbsp;<dl><dt>physicalRecord</dt><dd>Type: <a href="T_GSF_PQDIF_Physical_Record">GSF.PQDIF.Physical.Record</a><br />The physical record used to create the data source record.</dd></dl>

#### Return Value
Type: <a href="T_GSF_PQDIF_Logical_DataSourceRecord">DataSourceRecord</a><br />The new data source record, or null if the physical record does not define a data source record.

## See Also


#### Reference
<a href="T_GSF_PQDIF_Logical_DataSourceRecord">DataSourceRecord Class</a><br /><a href="N_GSF_PQDIF_Logical">GSF.PQDIF.Logical Namespace</a><br />