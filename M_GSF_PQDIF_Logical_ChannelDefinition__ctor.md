# ChannelDefinition Constructor 
 

Creates a new instance of the <a href="T_GSF_PQDIF_Logical_ChannelDefinition">ChannelDefinition</a> class.

**Namespace:**&nbsp;<a href="N_GSF_PQDIF_Logical">GSF.PQDIF.Logical</a><br />**Assembly:**&nbsp;GSF.PQDIF (in GSF.PQDIF.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public ChannelDefinition(
	<a href="T_GSF_PQDIF_Physical_CollectionElement">CollectionElement</a> physicalStructure,
	<a href="T_GSF_PQDIF_Logical_DataSourceRecord">DataSourceRecord</a> dataSource
)
```

**VB**<br />
``` VB
Public Sub New ( 
	physicalStructure As <a href="T_GSF_PQDIF_Physical_CollectionElement">CollectionElement</a>,
	dataSource As <a href="T_GSF_PQDIF_Logical_DataSourceRecord">DataSourceRecord</a>
)
```

**C++**<br />
``` C++
public:
ChannelDefinition(
	<a href="T_GSF_PQDIF_Physical_CollectionElement">CollectionElement</a>^ physicalStructure, 
	<a href="T_GSF_PQDIF_Logical_DataSourceRecord">DataSourceRecord</a>^ dataSource
)
```

**F#**<br />
``` F#
new : 
        physicalStructure : <a href="T_GSF_PQDIF_Physical_CollectionElement">CollectionElement</a> * 
        dataSource : <a href="T_GSF_PQDIF_Logical_DataSourceRecord">DataSourceRecord</a> -> ChannelDefinition
```

**JavaScript**<br />
``` JavaScript
GSF.PQDIF.Logical.ChannelDefinition = function(physicalStructure, dataSource);
```


#### Parameters
&nbsp;<dl><dt>physicalStructure</dt><dd>Type: <a href="T_GSF_PQDIF_Physical_CollectionElement">GSF.PQDIF.Physical.CollectionElement</a><br />The collection element which is the physical structure of the channel definition.</dd><dt>dataSource</dt><dd>Type: <a href="T_GSF_PQDIF_Logical_DataSourceRecord">GSF.PQDIF.Logical.DataSourceRecord</a><br />The data source in which the channel definition resides.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_PQDIF_Logical_ChannelDefinition">ChannelDefinition Class</a><br /><a href="N_GSF_PQDIF_Logical">GSF.PQDIF.Logical Namespace</a><br />