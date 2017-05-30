# MonitorSettingsRecord.CreateMonitorSettingsRecord Method 
 

Creates a new monitor settings record from the given physical record if the physical record is of type monitor settings. Returns null if it is not.

**Namespace:**&nbsp;<a href="N_GSF_PQDIF_Logical">GSF.PQDIF.Logical</a><br />**Assembly:**&nbsp;GSF.PQDIF (in GSF.PQDIF.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="T_GSF_PQDIF_Logical_MonitorSettingsRecord">MonitorSettingsRecord</a> CreateMonitorSettingsRecord(
	<a href="T_GSF_PQDIF_Physical_Record">Record</a> physicalRecord
)
```

**VB**<br />
``` VB
Public Shared Function CreateMonitorSettingsRecord ( 
	physicalRecord As <a href="T_GSF_PQDIF_Physical_Record">Record</a>
) As <a href="T_GSF_PQDIF_Logical_MonitorSettingsRecord">MonitorSettingsRecord</a>
```

**C++**<br />
``` C++
public:
static <a href="T_GSF_PQDIF_Logical_MonitorSettingsRecord">MonitorSettingsRecord</a>^ CreateMonitorSettingsRecord(
	<a href="T_GSF_PQDIF_Physical_Record">Record</a>^ physicalRecord
)
```

**F#**<br />
``` F#
static member CreateMonitorSettingsRecord : 
        physicalRecord : <a href="T_GSF_PQDIF_Physical_Record">Record</a> -> <a href="T_GSF_PQDIF_Logical_MonitorSettingsRecord">MonitorSettingsRecord</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.PQDIF.Logical.MonitorSettingsRecord.CreateMonitorSettingsRecord = function(physicalRecord);
```


#### Parameters
&nbsp;<dl><dt>physicalRecord</dt><dd>Type: <a href="T_GSF_PQDIF_Physical_Record">GSF.PQDIF.Physical.Record</a><br />The physical record used to create the monitor settings record.</dd></dl>

#### Return Value
Type: <a href="T_GSF_PQDIF_Logical_MonitorSettingsRecord">MonitorSettingsRecord</a><br />The new monitor settings record, or null if the physical record does not define a monitor settings record.

## See Also


#### Reference
<a href="T_GSF_PQDIF_Logical_MonitorSettingsRecord">MonitorSettingsRecord Class</a><br /><a href="N_GSF_PQDIF_Logical">GSF.PQDIF.Logical Namespace</a><br />