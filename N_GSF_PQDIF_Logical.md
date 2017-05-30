# GSF.PQDIF.Logical Namespace
 

\[Missing <summary> documentation for "N:GSF.PQDIF.Logical"\]


## Classes
&nbsp;<table><tr><th></th><th>Class</th><th>Description</th></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_PQDIF_Logical_ChannelDefinition">ChannelDefinition</a></td><td>
Represents a channel definition in a PQDIF file. The channel definition resides within a <a href="T_GSF_PQDIF_Logical_DataSourceRecord">DataSourceRecord</a> and defines a <a href="T_GSF_PQDIF_Logical_ChannelInstance">ChannelInstance</a>.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_PQDIF_Logical_ChannelInstance">ChannelInstance</a></td><td>
Represents a channel instance in a PQDIF file. A channel instance resides in an <a href="P_GSF_PQDIF_Logical_ChannelInstance_ObservationRecord">ObservationRecord</a>, and is defined by a <a href="T_GSF_PQDIF_Logical_ChannelDefinition">ChannelDefinition</a> inside the observation record's <a href="T_GSF_PQDIF_Logical_DataSourceRecord">DataSourceRecord</a>.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_PQDIF_Logical_ChannelSetting">ChannelSetting</a></td><td>
Represents a channel setting in a PQDIF file. A channel setting resides in an <a href="P_GSF_PQDIF_Logical_ChannelSetting_MonitorSettingsRecord">MonitorSettingsRecord</a>, and is defined by a <a href="T_GSF_PQDIF_Logical_ChannelDefinition">ChannelDefinition</a> inside the observation record's <a href="T_GSF_PQDIF_Logical_DataSourceRecord">DataSourceRecord</a>.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_PQDIF_Logical_ContainerRecord">ContainerRecord</a></td><td>
Represents the container record in a PQDIF file. There can be only one container record in a PQDIF file, and it is the first physical <a href="T_GSF_PQDIF_Physical_Record">Record</a>.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_PQDIF_Logical_DataSourceRecord">DataSourceRecord</a></td><td>
Represents a data source record in a PQDIF file. The data source record contains information about the source of the data in an <a href="T_GSF_PQDIF_Logical_ObservationRecord">ObservationRecord</a>.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_PQDIF_Logical_Equipment">Equipment</a></td><td>
Power quality equipment and software.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_PQDIF_Logical_LogicalParser">LogicalParser</a></td><td>
Represents a parser which parses the logical structure of a PQDIF file.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_PQDIF_Logical_LogicalWriter">LogicalWriter</a></td><td>
Represents a writer used to create files using the PQDIF file format.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_PQDIF_Logical_MissingTag">MissingTag</a></td><td>
Represents an exception</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_PQDIF_Logical_MonitorSettingsRecord">MonitorSettingsRecord</a></td><td>
Represents a monitor settings record in a PQDIF file.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_PQDIF_Logical_ObservationRecord">ObservationRecord</a></td><td>
Represents an observation record in a PQDIF file.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_PQDIF_Logical_QuantityCharacteristic">QuantityCharacteristic</a></td><td>
Specifies additional detail about the meaning of the series data.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_PQDIF_Logical_QuantityType">QuantityType</a></td><td>
The high-level description of the type of quantity which is being captured by a channel.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_PQDIF_Logical_SeriesDefinition">SeriesDefinition</a></td><td>
Definition of a <a href="T_GSF_PQDIF_Logical_SeriesInstance">SeriesInstance</a>.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_PQDIF_Logical_SeriesInstance">SeriesInstance</a></td><td>
Represents an instance of a series in a PQDIF file. A series instance resides in a <a href="T_GSF_PQDIF_Logical_ChannelInstance">ChannelInstance</a> and is defined by a <a href="T_GSF_PQDIF_Logical_SeriesDefinition">SeriesDefinition</a>.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_PQDIF_Logical_SeriesValueType">SeriesValueType</a></td><td>
Defines tags used to identify different series value types.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_PQDIF_Logical_Vendor">Vendor</a></td><td>
Vendors for power quality hardware.</td></tr></table>

## Enumerations
&nbsp;<table><tr><th></th><th>Enumeration</th><th>Description</th></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_GSF_PQDIF_Logical_Phase">Phase</a></td><td>
Phase types.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_GSF_PQDIF_Logical_QuantityMeasured">QuantityMeasured</a></td><td>
Physical quantity under measurement.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_GSF_PQDIF_Logical_QuantityUnits">QuantityUnits</a></td><td>
Units of data defined in a PQDIF file.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_GSF_PQDIF_Logical_StorageMethods">StorageMethods</a></td><td>
Defines flags that determine the how the data is stored in a series instance.</td></tr></table>&nbsp;
