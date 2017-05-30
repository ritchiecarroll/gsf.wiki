# ConfigurationFrameParsingState Properties
 

The <a href="T_GSF_PhasorProtocols_Macrodyne_ConfigurationFrameParsingState">ConfigurationFrameParsingState</a> type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ChannelFrameParsingStateBase_1_CellCount">CellCount</a></td><td>
Gets or sets number of cells that are expected in associated <a href="T_GSF_PhasorProtocols_IChannelFrame">IChannelFrame</a> being parsed.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelFrameParsingStateBase_1">ChannelFrameParsingStateBase(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ChannelFrameParsingStateBase_1_CreateNewCell">CreateNewCell</a></td><td>
Gets reference to delegate used to create a new <a href="T_GSF_PhasorProtocols_IChannelCell">IChannelCell</a> object.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelFrameParsingStateBase_1">ChannelFrameParsingStateBase(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_Macrodyne_ConfigurationFrameParsingState_HeaderFrame">HeaderFrame</a></td><td>
Gets or sets the header frame, which contains the unit ID (i.e., station name), of the device.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ChannelParsingStateBase_ParsedBinaryLength">ParsedBinaryLength</a></td><td>
Gets or sets the length of the associated <a href="T_GSF_PhasorProtocols_IChannel">IChannel</a> object being parsed from the binary image.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelParsingStateBase">ChannelParsingStateBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ChannelFrameParsingStateBase_1_TrustHeaderLength">TrustHeaderLength</a></td><td>
Gets or sets flag that determines if header lengths should be trusted over parsed byte count.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelFrameParsingStateBase_1">ChannelFrameParsingStateBase(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ChannelFrameParsingStateBase_1_ValidateCheckSum">ValidateCheckSum</a></td><td>
Gets or sets flag that determines if frame's check-sum should be validated.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelFrameParsingStateBase_1">ChannelFrameParsingStateBase(T)</a>.)</td></tr></table>&nbsp;
<a href="#configurationframeparsingstate-properties">Back to Top</a>

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_Macrodyne_ConfigurationFrameParsingState">ConfigurationFrameParsingState Class</a><br /><a href="N_GSF_PhasorProtocols_Macrodyne">GSF.PhasorProtocols.Macrodyne Namespace</a><br />