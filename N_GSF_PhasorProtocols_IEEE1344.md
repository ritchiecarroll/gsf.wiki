# GSF.PhasorProtocols.IEEE1344 Namespace
 

Contains an implementation of the phasor classes used to parse or generate a stream of data in the IEEE 1344-1995 standard format.


## Classes
&nbsp;<table><tr><th></th><th>Class</th><th>Description</th></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_PhasorProtocols_IEEE1344_CommandFrame">CommandFrame</a></td><td>
Represents the IEEE 1344 implementation of a <a href="T_GSF_PhasorProtocols_ICommandFrame">ICommandFrame</a> that can be sent or received.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_PhasorProtocols_IEEE1344_Common">Common</a></td><td>
Common IEEE 1344 declarations and functions.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_PhasorProtocols_IEEE1344_CommonFrameHeader">CommonFrameHeader</a></td><td>
Represents the common header for all IEEE 1344 frames of data.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_PhasorProtocols_IEEE1344_ConfigurationCell">ConfigurationCell</a></td><td>
Represents the IEEE 1344 implementation of a <a href="T_GSF_PhasorProtocols_IConfigurationCell">IConfigurationCell</a> that can be sent or received.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_PhasorProtocols_IEEE1344_ConfigurationCellCollection">ConfigurationCellCollection</a></td><td>
Represents a IEEE 1344 implementation of a collection of <a href="T_GSF_PhasorProtocols_IConfigurationCell">IConfigurationCell</a> objects.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_PhasorProtocols_IEEE1344_ConfigurationFrame">ConfigurationFrame</a></td><td>
Represents the IEEE 1344 implementation of a <a href="T_GSF_PhasorProtocols_IConfigurationFrame">IConfigurationFrame</a> that can be sent or received.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_PhasorProtocols_IEEE1344_DataCell">DataCell</a></td><td>
Represents the IEEE 1344 implementation of a <a href="T_GSF_PhasorProtocols_IDataCell">IDataCell</a> that can be sent or received.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_PhasorProtocols_IEEE1344_DataCellCollection">DataCellCollection</a></td><td>
Represents a IEEE 1344 implementation of a collection of <a href="T_GSF_PhasorProtocols_IDataCell">IDataCell</a> objects.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_PhasorProtocols_IEEE1344_DataFrame">DataFrame</a></td><td>
Represents the IEEE 1344 implementation of a <a href="T_GSF_PhasorProtocols_IDataFrame">IDataFrame</a> that can be sent or received.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_PhasorProtocols_IEEE1344_DigitalDefinition">DigitalDefinition</a></td><td>
Represents the IEEE 1344 implementation of a <a href="T_GSF_PhasorProtocols_IDigitalDefinition">IDigitalDefinition</a>.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_PhasorProtocols_IEEE1344_DigitalValue">DigitalValue</a></td><td>
Represents the IEEE 1344 implementation of a <a href="T_GSF_PhasorProtocols_IDigitalValue">IDigitalValue</a>.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_PhasorProtocols_IEEE1344_FrameImageCollector">FrameImageCollector</a></td><td>
Collects frame images until a full IEEE 1344 frame has been received.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_PhasorProtocols_IEEE1344_FrameParser">FrameParser</a></td><td>
Represents a frame parser for an IEEE 1344 binary data stream that returns parsed data via events.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_PhasorProtocols_IEEE1344_FrequencyDefinition">FrequencyDefinition</a></td><td>
Represents the IEEE 1344 implementation of a <a href="T_GSF_PhasorProtocols_IFrequencyDefinition">IFrequencyDefinition</a>.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_PhasorProtocols_IEEE1344_FrequencyValue">FrequencyValue</a></td><td>
Represents the IEEE 1344 implementation of a <a href="T_GSF_PhasorProtocols_IFrequencyValue">IFrequencyValue</a>.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_PhasorProtocols_IEEE1344_HeaderFrame">HeaderFrame</a></td><td>
Represents the IEEE 1344 implementation of a <a href="T_GSF_PhasorProtocols_IHeaderFrame">IHeaderFrame</a> that can be sent or received.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_PhasorProtocols_IEEE1344_PhasorDefinition">PhasorDefinition</a></td><td>
Represents the IEEE 1344 implementation of a <a href="T_GSF_PhasorProtocols_IPhasorDefinition">IPhasorDefinition</a>.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_PhasorProtocols_IEEE1344_PhasorValue">PhasorValue</a></td><td>
Represents the IEEE 1344 implementation of a <a href="T_GSF_PhasorProtocols_IPhasorValue">IPhasorValue</a>.</td></tr></table>

## Enumerations
&nbsp;<table><tr><th></th><th>Enumeration</th><th>Description</th></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_GSF_PhasorProtocols_IEEE1344_FrameType">FrameType</a></td><td>
IEEE 1344 frame types enumeration.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_GSF_PhasorProtocols_IEEE1344_TriggerStatus">TriggerStatus</a></td><td>
IEEE 1344 trigger status enumeration.</td></tr></table>&nbsp;
