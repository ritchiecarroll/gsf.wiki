# GSF.PhasorProtocols.SelFastMessage Namespace
 

Contains an implementation of the phasor classes used to parse or generate a stream of data in the SEL Fast Message format used by a variety of SEL devices.


## Classes
&nbsp;<table><tr><th></th><th>Class</th><th>Description</th></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_PhasorProtocols_SelFastMessage_CommandFrame">CommandFrame</a></td><td>
Represents the SEL Fast Message implementation of a <a href="T_GSF_PhasorProtocols_ICommandFrame">ICommandFrame</a> that can be sent or received.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_PhasorProtocols_SelFastMessage_Common">Common</a></td><td>
Common SEL Fast Message declarations and functions.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_PhasorProtocols_SelFastMessage_CommonFrameHeader">CommonFrameHeader</a></td><td>
Represents the common header for all SEL Fast Message frames of data.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_PhasorProtocols_SelFastMessage_ConfigurationCell">ConfigurationCell</a></td><td>
Represents the SEL Fast Message implementation of a <a href="T_GSF_PhasorProtocols_IConfigurationCell">IConfigurationCell</a> that can be sent or received.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_PhasorProtocols_SelFastMessage_ConfigurationCellCollection">ConfigurationCellCollection</a></td><td>
Represents a SEL Fast Message implementation of a collection of <a href="T_GSF_PhasorProtocols_IConfigurationCell">IConfigurationCell</a> objects.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_PhasorProtocols_SelFastMessage_ConfigurationFrame">ConfigurationFrame</a></td><td>
Represents the SEL Fast Message implementation of a <a href="T_GSF_PhasorProtocols_IConfigurationFrame">IConfigurationFrame</a> that can be sent or received.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_PhasorProtocols_SelFastMessage_ConnectionParameters">ConnectionParameters</a></td><td>
Represents the extra connection parameters required for a connection to a SEL device.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_PhasorProtocols_SelFastMessage_DataCell">DataCell</a></td><td>
Represents the SEL Fast Message implementation of a <a href="T_GSF_PhasorProtocols_IDataCell">IDataCell</a> that can be sent or received.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_PhasorProtocols_SelFastMessage_DataCellCollection">DataCellCollection</a></td><td>
Represents a SEL Fast Message implementation of a collection of <a href="T_GSF_PhasorProtocols_IDataCell">IDataCell</a> objects.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_PhasorProtocols_SelFastMessage_DataFrame">DataFrame</a></td><td>
Represents the SEL Fast Message implementation of a <a href="T_GSF_PhasorProtocols_IDataFrame">IDataFrame</a> that can be sent or received.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_PhasorProtocols_SelFastMessage_FrameParser">FrameParser</a></td><td>
Represents a frame parser for a SEL Fast Message binary data stream that returns parsed data via events.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_PhasorProtocols_SelFastMessage_FrequencyDefinition">FrequencyDefinition</a></td><td>
Represents the SEL Fast Message implementation of a <a href="T_GSF_PhasorProtocols_IFrequencyDefinition">IFrequencyDefinition</a>.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_PhasorProtocols_SelFastMessage_FrequencyValue">FrequencyValue</a></td><td>
Represents the SEL Fast Message implementation of a <a href="T_GSF_PhasorProtocols_IFrequencyValue">IFrequencyValue</a>.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_PhasorProtocols_SelFastMessage_PhasorDefinition">PhasorDefinition</a></td><td>
Represents the SEL Fast Message implementation of a <a href="T_GSF_PhasorProtocols_IPhasorDefinition">IPhasorDefinition</a>.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_PhasorProtocols_SelFastMessage_PhasorValue">PhasorValue</a></td><td>
Represents the SEL Fast Message implementation of a <a href="T_GSF_PhasorProtocols_IPhasorValue">IPhasorValue</a>.</td></tr></table>

## Enumerations
&nbsp;<table><tr><th></th><th>Enumeration</th><th>Description</th></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_GSF_PhasorProtocols_SelFastMessage_DeviceCommand">DeviceCommand</a></td><td>
SEL Fast Message device commands enumeration.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_GSF_PhasorProtocols_SelFastMessage_FrameSize">FrameSize</a></td><td>
SEL Fast Message PMDATA setting frame size enumeration.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_GSF_PhasorProtocols_SelFastMessage_MessagePeriod">MessagePeriod</a></td><td>
SEL Fast Message frame rate enumeration.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_GSF_PhasorProtocols_SelFastMessage_StatusFlags">StatusFlags</a></td><td>
SEL Fast Message status word flags enumeration.</td></tr></table>&nbsp;
