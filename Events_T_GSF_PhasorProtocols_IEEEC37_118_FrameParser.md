# FrameParser Events
 

The <a href="T_GSF_PhasorProtocols_IEEEC37_118_FrameParser">FrameParser</a> type exposes the following members.


## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Parsing_BinaryImageParserBase_BufferParsed">BufferParsed</a></td><td>
Occurs when buffer parsing has completed.
 (Inherited from <a href="T_GSF_Parsing_BinaryImageParserBase">BinaryImageParserBase</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_PhasorProtocols_FrameParserBase_1_ConfigurationChanged">ConfigurationChanged</a></td><td>
Occurs when a device sends a notification that its configuration has changed.
 (Inherited from <a href="T_GSF_PhasorProtocols_FrameParserBase_1">FrameParserBase(TFrameIdentifier)</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Parsing_BinaryImageParserBase_DataDiscarded">DataDiscarded</a></td><td>
Occurs when data image fails deserialized due to an exception.
 (Inherited from <a href="T_GSF_Parsing_BinaryImageParserBase">BinaryImageParserBase</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Parsing_FrameImageParserBase_2_DataParsed">DataParsed</a></td><td>
Occurs when a data image is deserialized successfully to one of the output types that the data image represents.
 (Inherited from <a href="T_GSF_Parsing_FrameImageParserBase_2">FrameImageParserBase(TTypeIdentifier, TOutputType)</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Parsing_FrameImageParserBase_2_DuplicateTypeHandlerEncountered">DuplicateTypeHandlerEncountered</a></td><td>
Occurs when more than one type has been defined that can deserialize the specified output type.
 (Inherited from <a href="T_GSF_Parsing_FrameImageParserBase_2">FrameImageParserBase(TTypeIdentifier, TOutputType)</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Parsing_FrameImageParserBase_2_OutputTypeNotFound">OutputTypeNotFound</a></td><td>
Occurs when matching an output type for deserializing the data image could not be found.
 (Inherited from <a href="T_GSF_Parsing_FrameImageParserBase_2">FrameImageParserBase(TTypeIdentifier, TOutputType)</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Parsing_BinaryImageParserBase_ParsingException">ParsingException</a></td><td>
Occurs when an <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> is encountered while attempting to parse data.
 (Inherited from <a href="T_GSF_Parsing_BinaryImageParserBase">BinaryImageParserBase</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_PhasorProtocols_IEEEC37_118_FrameParser_ReceivedCommandFrame">ReceivedCommandFrame</a></td><td>
Occurs when an IEEE C37.118 <a href="T_GSF_PhasorProtocols_IEEEC37_118_CommandFrame">CommandFrame</a> has been received.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_PhasorProtocols_FrameParserBase_1_ReceivedConfigurationFrame">ReceivedConfigurationFrame</a></td><td>
Occurs when a <a href="T_GSF_PhasorProtocols_IConfigurationFrame">IConfigurationFrame</a> has been received.
 (Inherited from <a href="T_GSF_PhasorProtocols_FrameParserBase_1">FrameParserBase(TFrameIdentifier)</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_PhasorProtocols_IEEEC37_118_FrameParser_ReceivedConfigurationFrame1">ReceivedConfigurationFrame1</a></td><td>
Occurs when an IEEE C37.118 <a href="T_GSF_PhasorProtocols_IEEEC37_118_ConfigurationFrame1">ConfigurationFrame1</a> has been received.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_PhasorProtocols_IEEEC37_118_FrameParser_ReceivedConfigurationFrame2">ReceivedConfigurationFrame2</a></td><td>
Occurs when an IEEE C37.118 <a href="T_GSF_PhasorProtocols_IEEEC37_118_ConfigurationFrame2">ConfigurationFrame2</a> has been received.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_PhasorProtocols_IEEEC37_118_FrameParser_ReceivedDataFrame">ReceivedDataFrame</a></td><td>
Occurs when an IEEE C37.118 <a href="T_GSF_PhasorProtocols_IEEEC37_118_DataFrame">DataFrame</a> has been received.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_PhasorProtocols_FrameParserBase_1_ReceivedFrameBufferImage">ReceivedFrameBufferImage</a></td><td>
Occurs when a frame image has been received, event includes buffer.
 (Inherited from <a href="T_GSF_PhasorProtocols_FrameParserBase_1">FrameParserBase(TFrameIdentifier)</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_PhasorProtocols_FrameParserBase_1_ReceivedFrameImage">ReceivedFrameImage</a></td><td>
Occurs when a frame image has been received.
 (Inherited from <a href="T_GSF_PhasorProtocols_FrameParserBase_1">FrameParserBase(TFrameIdentifier)</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_PhasorProtocols_IEEEC37_118_FrameParser_ReceivedHeaderFrame">ReceivedHeaderFrame</a></td><td>
Occurs when an IEEE C37.118 <a href="T_GSF_PhasorProtocols_IEEEC37_118_HeaderFrame">HeaderFrame</a> has been received.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_PhasorProtocols_FrameParserBase_1_ReceivedUndeterminedFrame">ReceivedUndeterminedFrame</a></td><td>
Occurs when an undetermined <a href="T_GSF_PhasorProtocols_IChannelFrame">IChannelFrame</a> has been received.
 (Inherited from <a href="T_GSF_PhasorProtocols_FrameParserBase_1">FrameParserBase(TFrameIdentifier)</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Parsing_MultiSourceFrameImageParserBase_3_SourceDataParsed">SourceDataParsed</a></td><td>
Occurs when a data image is deserialized successfully to one or more of the output types that the data image represents.
 (Inherited from <a href="T_GSF_Parsing_MultiSourceFrameImageParserBase_3">MultiSourceFrameImageParserBase(TSourceIdentifier, TTypeIdentifier, TOutputType)</a>.)</td></tr></table>&nbsp;
<a href="#frameparser-events">Back to Top</a>

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_IEEEC37_118_FrameParser">FrameParser Class</a><br /><a href="N_GSF_PhasorProtocols_IEEEC37_118">GSF.PhasorProtocols.IEEEC37_118 Namespace</a><br />