# ChannelInstance Constructor 
 

Creates a new instance of the <a href="T_GSF_PQDIF_Logical_ChannelInstance">ChannelInstance</a> class.

**Namespace:**&nbsp;<a href="N_GSF_PQDIF_Logical">GSF.PQDIF.Logical</a><br />**Assembly:**&nbsp;GSF.PQDIF (in GSF.PQDIF.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public ChannelInstance(
	<a href="T_GSF_PQDIF_Physical_CollectionElement">CollectionElement</a> physicalStructure,
	<a href="T_GSF_PQDIF_Logical_ObservationRecord">ObservationRecord</a> observationRecord
)
```

**VB**<br />
``` VB
Public Sub New ( 
	physicalStructure As <a href="T_GSF_PQDIF_Physical_CollectionElement">CollectionElement</a>,
	observationRecord As <a href="T_GSF_PQDIF_Logical_ObservationRecord">ObservationRecord</a>
)
```

**C++**<br />
``` C++
public:
ChannelInstance(
	<a href="T_GSF_PQDIF_Physical_CollectionElement">CollectionElement</a>^ physicalStructure, 
	<a href="T_GSF_PQDIF_Logical_ObservationRecord">ObservationRecord</a>^ observationRecord
)
```

**F#**<br />
``` F#
new : 
        physicalStructure : <a href="T_GSF_PQDIF_Physical_CollectionElement">CollectionElement</a> * 
        observationRecord : <a href="T_GSF_PQDIF_Logical_ObservationRecord">ObservationRecord</a> -> ChannelInstance
```

**JavaScript**<br />
``` JavaScript
GSF.PQDIF.Logical.ChannelInstance = function(physicalStructure, observationRecord);
```


#### Parameters
&nbsp;<dl><dt>physicalStructure</dt><dd>Type: <a href="T_GSF_PQDIF_Physical_CollectionElement">GSF.PQDIF.Physical.CollectionElement</a><br />The collection element which is the physical structure of the channel instance.</dd><dt>observationRecord</dt><dd>Type: <a href="T_GSF_PQDIF_Logical_ObservationRecord">GSF.PQDIF.Logical.ObservationRecord</a><br />The observation record in which the channel instance resides.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_PQDIF_Logical_ChannelInstance">ChannelInstance Class</a><br /><a href="N_GSF_PQDIF_Logical">GSF.PQDIF.Logical Namespace</a><br />