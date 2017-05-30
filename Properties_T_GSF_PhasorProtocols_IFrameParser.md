# IFrameParser Properties
 

The <a href="T_GSF_PhasorProtocols_IFrameParser">IFrameParser</a> type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IFrameParser_CheckSumValidationFrameTypes">CheckSumValidationFrameTypes</a></td><td>
Gets or sets flags that determine if check-sums for specified frames should be validated.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IFrameParser_ConfigurationFrame">ConfigurationFrame</a></td><td>
Gets or sets current <a href="T_GSF_PhasorProtocols_IConfigurationFrame">IConfigurationFrame</a> used for parsing <a href="T_GSF_PhasorProtocols_IDataFrame">IDataFrame</a>'s encountered in the data stream from a device.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IFrameParser_ConnectionParameters">ConnectionParameters</a></td><td>
Gets or sets any connection specific <a href="T_GSF_PhasorProtocols_IConnectionParameters">IConnectionParameters</a> that may be needed for parsing.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IFrameParser_Enabled">Enabled</a></td><td>
Gets or sets a boolean value that indicates whether the data parser is currently enabled.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IProvideStatus_Name">Name</a></td><td>
Gets the name of the object providing status information.
 (Inherited from <a href="T_GSF_IProvideStatus">IProvideStatus</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IFrameParser_QueuedBuffers">QueuedBuffers</a></td><td>
Gets the total number of buffers that are currently queued for processing, if any.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IFrameParser_QueuedOutputs">QueuedOutputs</a></td><td>
Gets the total number of frames that are currently queued for publication, if any.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IFrameParser_RedundantFramesPerPacket">RedundantFramesPerPacket</a></td><td>
Gets the number of redundant frames in each packet.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IProvideStatus_Status">Status</a></td><td>
Gets the current status details about object providing status information.
 (Inherited from <a href="T_GSF_IProvideStatus">IProvideStatus</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_IFrameParser_TrustHeaderLength">TrustHeaderLength</a></td><td>
Gets or sets flag that determines if header lengths should be trusted over parsed byte count.</td></tr></table>&nbsp;
<a href="#iframeparser-properties">Back to Top</a>

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_IFrameParser">IFrameParser Interface</a><br /><a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />