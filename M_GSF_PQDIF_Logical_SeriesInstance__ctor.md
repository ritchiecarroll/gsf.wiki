# SeriesInstance Constructor 
 

Creates a new instance of the <a href="T_GSF_PQDIF_Logical_SeriesInstance">SeriesInstance</a> class.

**Namespace:**&nbsp;<a href="N_GSF_PQDIF_Logical">GSF.PQDIF.Logical</a><br />**Assembly:**&nbsp;GSF.PQDIF (in GSF.PQDIF.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public SeriesInstance(
	<a href="T_GSF_PQDIF_Physical_CollectionElement">CollectionElement</a> physicalStructure,
	<a href="T_GSF_PQDIF_Logical_ChannelInstance">ChannelInstance</a> channel,
	<a href="T_GSF_PQDIF_Logical_SeriesDefinition">SeriesDefinition</a> definition
)
```

**VB**<br />
``` VB
Public Sub New ( 
	physicalStructure As <a href="T_GSF_PQDIF_Physical_CollectionElement">CollectionElement</a>,
	channel As <a href="T_GSF_PQDIF_Logical_ChannelInstance">ChannelInstance</a>,
	definition As <a href="T_GSF_PQDIF_Logical_SeriesDefinition">SeriesDefinition</a>
)
```

**C++**<br />
``` C++
public:
SeriesInstance(
	<a href="T_GSF_PQDIF_Physical_CollectionElement">CollectionElement</a>^ physicalStructure, 
	<a href="T_GSF_PQDIF_Logical_ChannelInstance">ChannelInstance</a>^ channel, 
	<a href="T_GSF_PQDIF_Logical_SeriesDefinition">SeriesDefinition</a>^ definition
)
```

**F#**<br />
``` F#
new : 
        physicalStructure : <a href="T_GSF_PQDIF_Physical_CollectionElement">CollectionElement</a> * 
        channel : <a href="T_GSF_PQDIF_Logical_ChannelInstance">ChannelInstance</a> * 
        definition : <a href="T_GSF_PQDIF_Logical_SeriesDefinition">SeriesDefinition</a> -> SeriesInstance
```

**JavaScript**<br />
``` JavaScript
GSF.PQDIF.Logical.SeriesInstance = function(physicalStructure, channel, definition);
```


#### Parameters
&nbsp;<dl><dt>physicalStructure</dt><dd>Type: <a href="T_GSF_PQDIF_Physical_CollectionElement">GSF.PQDIF.Physical.CollectionElement</a><br />The physical structure of the series instance.</dd><dt>channel</dt><dd>Type: <a href="T_GSF_PQDIF_Logical_ChannelInstance">GSF.PQDIF.Logical.ChannelInstance</a><br />The channel instance that this series instance resides in.</dd><dt>definition</dt><dd>Type: <a href="T_GSF_PQDIF_Logical_SeriesDefinition">GSF.PQDIF.Logical.SeriesDefinition</a><br />The series definition that defines this series instance.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_PQDIF_Logical_SeriesInstance">SeriesInstance Class</a><br /><a href="N_GSF_PQDIF_Logical">GSF.PQDIF.Logical Namespace</a><br />