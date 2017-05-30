# DataFrameParsingState Properties
 

The <a href="T_GSF_PhasorProtocols_BPAPDCstream_DataFrameParsingState">DataFrameParsingState</a> type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ChannelFrameParsingStateBase_1_CellCount">CellCount</a></td><td>
Gets or sets number of cells that are expected in associated <a href="T_GSF_PhasorProtocols_IChannelFrame">IChannelFrame</a> being parsed.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelFrameParsingStateBase_1">ChannelFrameParsingStateBase(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_BPAPDCstream_DataFrameParsingState_ConfigurationFrame">ConfigurationFrame</a></td><td>
Gets reference to the <a href="P_GSF_PhasorProtocols_BPAPDCstream_DataFrameParsingState_ConfigurationFrame">ConfigurationFrame</a> associated with the <a href="T_GSF_PhasorProtocols_BPAPDCstream_DataFrame">DataFrame</a> being parsed.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ChannelFrameParsingStateBase_1_CreateNewCell">CreateNewCell</a></td><td>
Gets reference to delegate used to create a new <a href="T_GSF_PhasorProtocols_IChannelCell">IChannelCell</a> object.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelFrameParsingStateBase_1">ChannelFrameParsingStateBase(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ChannelParsingStateBase_ParsedBinaryLength">ParsedBinaryLength</a></td><td>
Gets or sets the length of the associated <a href="T_GSF_PhasorProtocols_IChannel">IChannel</a> object being parsed from the binary image.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelParsingStateBase">ChannelParsingStateBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_BPAPDCstream_DataFrameParsingState_RemainingPdcBlockPmus">RemainingPdcBlockPmus</a></td><td>
Gets or sets the remaining number of PMU's the PDC block to be parsed.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ChannelFrameParsingStateBase_1_TrustHeaderLength">TrustHeaderLength</a></td><td>
Gets or sets flag that determines if header lengths should be trusted over parsed byte count.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelFrameParsingStateBase_1">ChannelFrameParsingStateBase(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ChannelFrameParsingStateBase_1_ValidateCheckSum">ValidateCheckSum</a></td><td>
Gets or sets flag that determines if frame's check-sum should be validated.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelFrameParsingStateBase_1">ChannelFrameParsingStateBase(T)</a>.)</td></tr></table>&nbsp;
<a href="#dataframeparsingstate-properties">Back to Top</a>

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_BPAPDCstream_DataFrameParsingState">DataFrameParsingState Class</a><br /><a href="N_GSF_PhasorProtocols_BPAPDCstream">GSF.PhasorProtocols.BPAPDCstream Namespace</a><br />