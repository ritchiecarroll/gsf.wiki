# ChannelSetting Constructor 
 

Creates a new instance of the <a href="T_GSF_PQDIF_Logical_ChannelSetting">ChannelSetting</a> class.

**Namespace:**&nbsp;<a href="N_GSF_PQDIF_Logical">GSF.PQDIF.Logical</a><br />**Assembly:**&nbsp;GSF.PQDIF (in GSF.PQDIF.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public ChannelSetting(
	<a href="T_GSF_PQDIF_Physical_CollectionElement">CollectionElement</a> physicalStructure,
	<a href="T_GSF_PQDIF_Logical_MonitorSettingsRecord">MonitorSettingsRecord</a> monitorSettingsRecord
)
```

**VB**<br />
``` VB
Public Sub New ( 
	physicalStructure As <a href="T_GSF_PQDIF_Physical_CollectionElement">CollectionElement</a>,
	monitorSettingsRecord As <a href="T_GSF_PQDIF_Logical_MonitorSettingsRecord">MonitorSettingsRecord</a>
)
```

**C++**<br />
``` C++
public:
ChannelSetting(
	<a href="T_GSF_PQDIF_Physical_CollectionElement">CollectionElement</a>^ physicalStructure, 
	<a href="T_GSF_PQDIF_Logical_MonitorSettingsRecord">MonitorSettingsRecord</a>^ monitorSettingsRecord
)
```

**F#**<br />
``` F#
new : 
        physicalStructure : <a href="T_GSF_PQDIF_Physical_CollectionElement">CollectionElement</a> * 
        monitorSettingsRecord : <a href="T_GSF_PQDIF_Logical_MonitorSettingsRecord">MonitorSettingsRecord</a> -> ChannelSetting
```

**JavaScript**<br />
``` JavaScript
GSF.PQDIF.Logical.ChannelSetting = function(physicalStructure, monitorSettingsRecord);
```


#### Parameters
&nbsp;<dl><dt>physicalStructure</dt><dd>Type: <a href="T_GSF_PQDIF_Physical_CollectionElement">GSF.PQDIF.Physical.CollectionElement</a><br />The collection element which is the physical structure of the channel setting.</dd><dt>monitorSettingsRecord</dt><dd>Type: <a href="T_GSF_PQDIF_Logical_MonitorSettingsRecord">GSF.PQDIF.Logical.MonitorSettingsRecord</a><br />The monitor settings record in which the channel setting resides.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_PQDIF_Logical_ChannelSetting">ChannelSetting Class</a><br /><a href="N_GSF_PQDIF_Logical">GSF.PQDIF.Logical Namespace</a><br />