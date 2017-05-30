# ObservationRecord.CreateObservationRecord Method 
 

Creates a new observation record from the given physical record if the physical record is of type observation. Returns null if it is not.

**Namespace:**&nbsp;<a href="N_GSF_PQDIF_Logical">GSF.PQDIF.Logical</a><br />**Assembly:**&nbsp;GSF.PQDIF (in GSF.PQDIF.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="T_GSF_PQDIF_Logical_ObservationRecord">ObservationRecord</a> CreateObservationRecord(
	<a href="T_GSF_PQDIF_Physical_Record">Record</a> physicalRecord,
	<a href="T_GSF_PQDIF_Logical_DataSourceRecord">DataSourceRecord</a> dataSource,
	<a href="T_GSF_PQDIF_Logical_MonitorSettingsRecord">MonitorSettingsRecord</a> settings
)
```

**VB**<br />
``` VB
Public Shared Function CreateObservationRecord ( 
	physicalRecord As <a href="T_GSF_PQDIF_Physical_Record">Record</a>,
	dataSource As <a href="T_GSF_PQDIF_Logical_DataSourceRecord">DataSourceRecord</a>,
	settings As <a href="T_GSF_PQDIF_Logical_MonitorSettingsRecord">MonitorSettingsRecord</a>
) As <a href="T_GSF_PQDIF_Logical_ObservationRecord">ObservationRecord</a>
```

**C++**<br />
``` C++
public:
static <a href="T_GSF_PQDIF_Logical_ObservationRecord">ObservationRecord</a>^ CreateObservationRecord(
	<a href="T_GSF_PQDIF_Physical_Record">Record</a>^ physicalRecord, 
	<a href="T_GSF_PQDIF_Logical_DataSourceRecord">DataSourceRecord</a>^ dataSource, 
	<a href="T_GSF_PQDIF_Logical_MonitorSettingsRecord">MonitorSettingsRecord</a>^ settings
)
```

**F#**<br />
``` F#
static member CreateObservationRecord : 
        physicalRecord : <a href="T_GSF_PQDIF_Physical_Record">Record</a> * 
        dataSource : <a href="T_GSF_PQDIF_Logical_DataSourceRecord">DataSourceRecord</a> * 
        settings : <a href="T_GSF_PQDIF_Logical_MonitorSettingsRecord">MonitorSettingsRecord</a> -> <a href="T_GSF_PQDIF_Logical_ObservationRecord">ObservationRecord</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.PQDIF.Logical.ObservationRecord.CreateObservationRecord = function(physicalRecord, dataSource, settings);
```


#### Parameters
&nbsp;<dl><dt>physicalRecord</dt><dd>Type: <a href="T_GSF_PQDIF_Physical_Record">GSF.PQDIF.Physical.Record</a><br />The physical record used to create the observation record.</dd><dt>dataSource</dt><dd>Type: <a href="T_GSF_PQDIF_Logical_DataSourceRecord">GSF.PQDIF.Logical.DataSourceRecord</a><br />The data source record that defines the channels in this observation record.</dd><dt>settings</dt><dd>Type: <a href="T_GSF_PQDIF_Logical_MonitorSettingsRecord">GSF.PQDIF.Logical.MonitorSettingsRecord</a><br />The monitor settings to be applied to this observation record.</dd></dl>

#### Return Value
Type: <a href="T_GSF_PQDIF_Logical_ObservationRecord">ObservationRecord</a><br />The new observation record, or null if the physical record does not define a observation record.

## See Also


#### Reference
<a href="T_GSF_PQDIF_Logical_ObservationRecord">ObservationRecord Class</a><br /><a href="N_GSF_PQDIF_Logical">GSF.PQDIF.Logical Namespace</a><br />