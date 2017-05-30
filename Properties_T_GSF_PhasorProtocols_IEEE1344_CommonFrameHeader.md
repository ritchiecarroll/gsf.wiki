# CommonFrameHeader Properties
 

The <a href="T_GSF_PhasorProtocols_IEEE1344_CommonFrameHeader">CommonFrameHeader</a> type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IEEE1344_CommonFrameHeader_BinaryImage">BinaryImage</a></td><td>
Gets the binary image of the common header portion of this frame.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IEEE1344_CommonFrameHeader_DataLength">DataLength</a></td><td>
Gets or sets the length of the data in the IEEE 1344 frame (i.e., the <a href="P_GSF_PhasorProtocols_IEEE1344_CommonFrameHeader_FrameLength">FrameLength</a> minus the header length and checksum: <a href="P_GSF_PhasorProtocols_IEEE1344_CommonFrameHeader_FrameLength">FrameLength</a> - 8).</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IEEE1344_CommonFrameHeader_FrameCount">FrameCount</a></td><td>
Gets or sets the total frame count.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IEEE1344_CommonFrameHeader_FrameImages">FrameImages</a></td><td>
Gets or sets reference to a <a href="T_GSF_PhasorProtocols_IEEE1344_FrameImageCollector">FrameImageCollector</a> associated the IEEE 1344 frame, if any.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IEEE1344_CommonFrameHeader_FrameLength">FrameLength</a></td><td>
Gets or sets the entire length of the IEEE 1344 frame.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IEEE1344_CommonFrameHeader_FrameType">FrameType</a></td><td>
Gets the fundamental frame type of this frame.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IEEE1344_CommonFrameHeader_IsFirstFrame">IsFirstFrame</a></td><td>
Gets or sets flag from that determines if this is the first frame image in a series of images representing an entire frame.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IEEE1344_CommonFrameHeader_IsLastFrame">IsLastFrame</a></td><td>
Gets or sets flag that determines if this is the last frame image in a series of images representing an entire frame.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IEEE1344_CommonFrameHeader_SampleCount">SampleCount</a></td><td>
Gets or sets the sample number (i.e., frame count) of this frame.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IEEE1344_CommonFrameHeader_State">State</a></td><td>
Gets or sets the parsing state for the <a href="T_GSF_PhasorProtocols_IEEE1344_CommonFrameHeader">CommonFrameHeader</a> object.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IEEE1344_CommonFrameHeader_Timestamp">Timestamp</a></td><td>
Gets or sets timestamp of this <a href="T_GSF_PhasorProtocols_IEEE1344_CommonFrameHeader">CommonFrameHeader</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IEEE1344_CommonFrameHeader_TimeTag">TimeTag</a></td><td>
Gets the timestamp of this frame in NTP format.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IEEE1344_CommonFrameHeader_TypeID">TypeID</a></td><td>
Gets or sets the IEEE 1344 specific frame type of this frame.</td></tr></table>&nbsp;
<a href="#commonframeheader-properties">Back to Top</a>

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_IEEE1344_CommonFrameHeader">CommonFrameHeader Class</a><br /><a href="N_GSF_PhasorProtocols_IEEE1344">GSF.PhasorProtocols.IEEE1344 Namespace</a><br />