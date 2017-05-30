# DataFrame Properties
 

The <a href="T_GSF_PhasorProtocols_IEC61850_90_5_DataFrame">DataFrame</a> type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ChannelFrameBase_1_AllowQueuedPublication">AllowQueuedPublication</a></td><td>
Gets flag that determines if frame image can be queued for publication or should be processed immediately.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelFrameBase_1">ChannelFrameBase(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IEC61850_90_5_DataFrame_Attributes">Attributes</a></td><td><a href="http://msdn2.microsoft.com/en-us/library/xfhwa508" target="_blank">Dictionary(TKey, TValue)</a> of string based property names and values for the <a href="T_GSF_PhasorProtocols_IEC61850_90_5_DataFrame">DataFrame</a> object.
 (Overrides <a href="P_GSF_PhasorProtocols_ChannelFrameBase_1_Attributes">ChannelFrameBase(T).Attributes</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IEC61850_90_5_DataFrame_BinaryImage">BinaryImage</a></td><td>
Gets the binary image of this <a href="T_GSF_PhasorProtocols_IEC61850_90_5_DataFrame">DataFrame</a> object.
 (Overrides <a href="P_GSF_PhasorProtocols_ChannelFrameBase_1_BinaryImage">ChannelFrameBase(T).BinaryImage</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IEC61850_90_5_DataFrame_BinaryLength">BinaryLength</a></td><td>
Gets the length of the <a href="P_GSF_PhasorProtocols_IEC61850_90_5_DataFrame_BinaryImage">BinaryImage</a>.
 (Overrides <a href="P_GSF_PhasorProtocols_ChannelFrameBase_1_BinaryLength">ChannelFrameBase(T).BinaryLength</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_PhasorProtocols_ChannelFrameBase_1_BodyImage">BodyImage</a></td><td>
Gets the binary body image of this <a href="T_GSF_PhasorProtocols_ChannelFrameBase_1">ChannelFrameBase(T)</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelFrameBase_1">ChannelFrameBase(T)</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_PhasorProtocols_ChannelFrameBase_1_BodyLength">BodyLength</a></td><td>
Gets the length of the <a href="P_GSF_PhasorProtocols_ChannelFrameBase_1_BodyImage">BodyImage</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelFrameBase_1">ChannelFrameBase(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IEC61850_90_5_DataFrame_Cells">Cells</a></td><td>
Gets reference to the <a href="T_GSF_PhasorProtocols_IEC61850_90_5_DataCellCollection">DataCellCollection</a> for this <a href="T_GSF_PhasorProtocols_IEC61850_90_5_DataFrame">DataFrame</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IEC61850_90_5_DataFrame_CommonHeader">CommonHeader</a></td><td>
Gets or sets current <a href="T_GSF_PhasorProtocols_IEC61850_90_5_CommonFrameHeader">CommonFrameHeader</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IEC61850_90_5_DataFrame_ConfigurationFrame">ConfigurationFrame</a></td><td>
Gets or sets <a href="P_GSF_PhasorProtocols_IEC61850_90_5_DataFrame_ConfigurationFrame">ConfigurationFrame</a> associated with this <a href="T_GSF_PhasorProtocols_IEC61850_90_5_DataFrame">DataFrame</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ChannelFrameBase_1_CreatedTimestamp">CreatedTimestamp</a></td><td>
Gets timestamp, in ticks, of when this <a href="T_GSF_PhasorProtocols_ChannelFrameBase_1">ChannelFrameBase(T)</a> was created.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelFrameBase_1">ChannelFrameBase(T)</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_PhasorProtocols_IEC61850_90_5_DataFrame_FooterImage">FooterImage</a></td><td>
Gets the binary footer image of the <a href="T_GSF_PhasorProtocols_IEC61850_90_5_DataFrame">DataFrame</a> object.
 (Overrides <a href="P_GSF_PhasorProtocols_ChannelBase_FooterImage">ChannelBase.FooterImage</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_PhasorProtocols_IEC61850_90_5_DataFrame_FooterLength">FooterLength</a></td><td>
Gets the length of the <a href="P_GSF_PhasorProtocols_IEC61850_90_5_DataFrame_FooterImage">FooterImage</a>.
 (Overrides <a href="P_GSF_Parsing_BinaryImageBase_FooterLength">BinaryImageBase.FooterLength</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_DataFrameBase_FrameType">FrameType</a></td><td>
Gets the <a href="T_GSF_PhasorProtocols_FundamentalFrameType">FundamentalFrameType</a> for this <a href="T_GSF_PhasorProtocols_DataFrameBase">DataFrameBase</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_DataFrameBase">DataFrameBase</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_PhasorProtocols_IEC61850_90_5_DataFrame_HeaderImage">HeaderImage</a></td><td>
Gets the binary header image of the <a href="T_GSF_PhasorProtocols_IEC61850_90_5_DataFrame">DataFrame</a> object.
 (Overrides <a href="P_GSF_PhasorProtocols_ChannelBase_HeaderImage">ChannelBase.HeaderImage</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_PhasorProtocols_IEC61850_90_5_DataFrame_HeaderLength">HeaderLength</a></td><td>
Gets the length of the header image.
 (Overrides <a href="P_GSF_Parsing_BinaryImageBase_HeaderLength">BinaryImageBase.HeaderLength</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_DataFrameBase_IDCode">IDCode</a></td><td>
Gets the numeric ID code for this <a href="T_GSF_PhasorProtocols_DataFrameBase">DataFrameBase</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_DataFrameBase">DataFrameBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ChannelFrameBase_1_LastSortedMeasurement">LastSortedMeasurement</a></td><td>
Gets or sets reference to last <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> that was sorted into this <a href="T_GSF_PhasorProtocols_ChannelFrameBase_1">ChannelFrameBase(T)</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelFrameBase_1">ChannelFrameBase(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ChannelFrameBase_1_Lifespan">Lifespan</a></td><td>
Gets the life-span of this <a href="T_GSF_PhasorProtocols_ChannelFrameBase_1">ChannelFrameBase(T)</a> since its creation.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelFrameBase_1">ChannelFrameBase(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ChannelFrameBase_1_Measurements">Measurements</a></td><td>
Keyed measurements in this <a href="T_GSF_PhasorProtocols_ChannelFrameBase_1">ChannelFrameBase(T)</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelFrameBase_1">ChannelFrameBase(T)</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_PhasorProtocols_ChannelFrameBase_1_ParsedBinaryLength">ParsedBinaryLength</a></td><td>
Gets the parsed binary length derived from the parsing state, if any.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelFrameBase_1">ChannelFrameBase(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ChannelFrameBase_1_Published">Published</a></td><td>
Gets or sets published state of this <a href="T_GSF_PhasorProtocols_ChannelFrameBase_1">ChannelFrameBase(T)</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelFrameBase_1">ChannelFrameBase(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IEC61850_90_5_DataFrame_QualityFlags">QualityFlags</a></td><td>
Gets or sets protocol specific quality flags for this <a href="T_GSF_PhasorProtocols_IEC61850_90_5_DataFrame">DataFrame</a>.
 (Overrides <a href="P_GSF_PhasorProtocols_DataFrameBase_QualityFlags">DataFrameBase.QualityFlags</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IEC61850_90_5_DataFrame_SampleCount">SampleCount</a></td><td>
Gets or sets sample count for the <a href="T_GSF_PhasorProtocols_IEC61850_90_5_DataFrame">DataFrame</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IEC61850_90_5_DataFrame_SampleSynchronization">SampleSynchronization</a></td><td>
Gets or sets IEC 61850-90-5 sample synchronization state.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ChannelFrameBase_1_SortedMeasurements">SortedMeasurements</a></td><td>
Gets or sets total number of measurements that have been sorted into this <a href="T_GSF_PhasorProtocols_ChannelFrameBase_1">ChannelFrameBase(T)</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelFrameBase_1">ChannelFrameBase(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ChannelFrameBase_1_Source">Source</a></td><td>
Gets or sets the data source identifier for this <a href="T_GSF_PhasorProtocols_ChannelFrameBase_1">ChannelFrameBase(T)</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelFrameBase_1">ChannelFrameBase(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_DataFrameBase_State">State</a></td><td>
Gets or sets the parsing state for the this <a href="T_GSF_PhasorProtocols_DataFrameBase">DataFrameBase</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_DataFrameBase">DataFrameBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ChannelBase_Tag">Tag</a></td><td>
Gets or sets a user definable reference to an object associated with this <a href="T_GSF_PhasorProtocols_ChannelBase">ChannelBase</a> object.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelBase">ChannelBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IEC61850_90_5_DataFrame_TimeQualityFlags">TimeQualityFlags</a></td><td>
Gets or sets the <a href="P_GSF_PhasorProtocols_IEC61850_90_5_DataFrame_TimeQualityFlags">TimeQualityFlags</a> associated with this <a href="T_GSF_PhasorProtocols_IEC61850_90_5_DataFrame">DataFrame</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IEC61850_90_5_DataFrame_TimeQualityIndicatorCode">TimeQualityIndicatorCode</a></td><td>
Gets or sets the <a href="P_GSF_PhasorProtocols_IEC61850_90_5_DataFrame_TimeQualityIndicatorCode">TimeQualityIndicatorCode</a> associated with this <a href="T_GSF_PhasorProtocols_IEC61850_90_5_DataFrame">DataFrame</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IEC61850_90_5_DataFrame_Timestamp">Timestamp</a></td><td>
Gets or sets exact timestamp, in ticks, of the data represented by this <a href="T_GSF_PhasorProtocols_IEC61850_90_5_DataFrame">DataFrame</a>.
 (Overrides <a href="P_GSF_PhasorProtocols_ChannelFrameBase_1_Timestamp">ChannelFrameBase(T).Timestamp</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ChannelFrameBase_1_TimeTag">TimeTag</a></td><td>
Gets UNIX based time representation of the ticks of this <a href="T_GSF_PhasorProtocols_ChannelFrameBase_1">ChannelFrameBase(T)</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelFrameBase_1">ChannelFrameBase(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ChannelFrameBase_1_TrustHeaderLength">TrustHeaderLength</a></td><td>
Gets or sets flag that determines if header lengths should be trusted over parsed byte count.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelFrameBase_1">ChannelFrameBase(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IEC61850_90_5_DataFrame_TypeID">TypeID</a></td><td>
Gets the identifier that is used to identify the IEC 61850-90-5 frame.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ChannelFrameBase_1_ValidateCheckSum">ValidateCheckSum</a></td><td>
Gets or sets flag that determines if frame's check-sum should be validated - this should normally be left as `true`.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelFrameBase_1">ChannelFrameBase(T)</a>.)</td></tr></table>&nbsp;
<a href="#dataframe-properties">Back to Top</a>

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_IEC61850_90_5_DataFrame">DataFrame Class</a><br /><a href="N_GSF_PhasorProtocols_IEC61850_90_5">GSF.PhasorProtocols.IEC61850_90_5 Namespace</a><br />