# SeriesDefinition Constructor 
 

Creates a new instance of the <a href="T_GSF_PQDIF_Logical_SeriesDefinition">SeriesDefinition</a> class.

**Namespace:**&nbsp;<a href="N_GSF_PQDIF_Logical">GSF.PQDIF.Logical</a><br />**Assembly:**&nbsp;GSF.PQDIF (in GSF.PQDIF.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public SeriesDefinition(
	<a href="T_GSF_PQDIF_Physical_CollectionElement">CollectionElement</a> physicalStructure,
	<a href="T_GSF_PQDIF_Logical_ChannelDefinition">ChannelDefinition</a> channelDefinition
)
```

**VB**<br />
``` VB
Public Sub New ( 
	physicalStructure As <a href="T_GSF_PQDIF_Physical_CollectionElement">CollectionElement</a>,
	channelDefinition As <a href="T_GSF_PQDIF_Logical_ChannelDefinition">ChannelDefinition</a>
)
```

**C++**<br />
``` C++
public:
SeriesDefinition(
	<a href="T_GSF_PQDIF_Physical_CollectionElement">CollectionElement</a>^ physicalStructure, 
	<a href="T_GSF_PQDIF_Logical_ChannelDefinition">ChannelDefinition</a>^ channelDefinition
)
```

**F#**<br />
``` F#
new : 
        physicalStructure : <a href="T_GSF_PQDIF_Physical_CollectionElement">CollectionElement</a> * 
        channelDefinition : <a href="T_GSF_PQDIF_Logical_ChannelDefinition">ChannelDefinition</a> -> SeriesDefinition
```

**JavaScript**<br />
``` JavaScript
GSF.PQDIF.Logical.SeriesDefinition = function(physicalStructure, channelDefinition);
```


#### Parameters
&nbsp;<dl><dt>physicalStructure</dt><dd>Type: <a href="T_GSF_PQDIF_Physical_CollectionElement">GSF.PQDIF.Physical.CollectionElement</a><br />The collection that is the physical structure of the series definition.</dd><dt>channelDefinition</dt><dd>Type: <a href="T_GSF_PQDIF_Logical_ChannelDefinition">GSF.PQDIF.Logical.ChannelDefinition</a><br />The channel definition in which the series definition resides.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_PQDIF_Logical_SeriesDefinition">SeriesDefinition Class</a><br /><a href="N_GSF_PQDIF_Logical">GSF.PQDIF.Logical Namespace</a><br />