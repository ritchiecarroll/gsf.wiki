# FrameParser Properties
 

The <a href="T_GSF_PhasorProtocols_BPAPDCstream_FrameParser">FrameParser</a> type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Parsing_BinaryImageParserBase_CanRead">CanRead</a></td><td>
Gets a value indicating whether the current stream supports reading.
 (Inherited from <a href="T_GSF_Parsing_BinaryImageParserBase">BinaryImageParserBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Parsing_BinaryImageParserBase_CanSeek">CanSeek</a></td><td>
Gets a value indicating whether the current stream supports seeking.
 (Inherited from <a href="T_GSF_Parsing_BinaryImageParserBase">BinaryImageParserBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/e1393y88" target="_blank">CanTimeout</a></td><td>
Gets a value that determines whether the current stream can time out.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Parsing_BinaryImageParserBase_CanWrite">CanWrite</a></td><td>
Gets a value indicating whether the current stream supports writing.
 (Inherited from <a href="T_GSF_Parsing_BinaryImageParserBase">BinaryImageParserBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_FrameParserBase_1_CheckSumValidationFrameTypes">CheckSumValidationFrameTypes</a></td><td>
Gets or sets flags that determine if check-sums for specified frames should be validated.
 (Inherited from <a href="T_GSF_PhasorProtocols_FrameParserBase_1">FrameParserBase(TFrameIdentifier)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_BPAPDCstream_FrameParser_ConfigurationFileName">ConfigurationFileName</a></td><td>
Gets or sets required external BPA PDCstream INI based configuration file.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_BPAPDCstream_FrameParser_ConfigurationFrame">ConfigurationFrame</a></td><td>
Gets or sets current <a href="T_GSF_PhasorProtocols_IConfigurationFrame">IConfigurationFrame</a> used for parsing <a href="T_GSF_PhasorProtocols_IDataFrame">IDataFrame</a>'s encountered in the data stream from a device.
 (Overrides <a href="P_GSF_PhasorProtocols_FrameParserBase_1_ConfigurationFrame">FrameParserBase(TFrameIdentifier).ConfigurationFrame</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_BPAPDCstream_FrameParser_ConnectionParameters">ConnectionParameters</a></td><td>
Gets or sets any connection specific <a href="T_GSF_PhasorProtocols_IConnectionParameters">IConnectionParameters</a> that may be needed for parsing.
 (Overrides <a href="P_GSF_PhasorProtocols_FrameParserBase_1_ConnectionParameters">FrameParserBase(TFrameIdentifier).ConnectionParameters</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Parsing_FrameImageParserBase_2_Enabled">Enabled</a></td><td>
Gets or sets a boolean value that indicates whether the frame image parser is currently enabled.
 (Inherited from <a href="T_GSF_Parsing_FrameImageParserBase_2">FrameImageParserBase(TTypeIdentifier, TOutputType)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Parsing_BinaryImageParserBase_Length">Length</a></td><td>
The parser is designed as a write only stream, so this method is not implemented.
 (Inherited from <a href="T_GSF_Parsing_BinaryImageParserBase">BinaryImageParserBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Parsing_BinaryImageParserBase_Name">Name</a></td><td>
Gets the name of <a href="T_GSF_Parsing_BinaryImageParserBase">BinaryImageParserBase</a>.
 (Inherited from <a href="T_GSF_Parsing_BinaryImageParserBase">BinaryImageParserBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_BPAPDCstream_FrameParser_ParseWordCountFromByte">ParseWordCountFromByte</a></td><td>
Gets or sets flag that interprets word count in packet header from a byte instead of a word.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Parsing_BinaryImageParserBase_Position">Position</a></td><td>
The parser is designed as a write only stream, so this method is not implemented.
 (Inherited from <a href="T_GSF_Parsing_BinaryImageParserBase">BinaryImageParserBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Parsing_BinaryImageParserBase_ProtocolSyncBytes">ProtocolSyncBytes</a></td><td>
Gets or sets synchronization bytes for this parsing implementation, if used.
 (Inherited from <a href="T_GSF_Parsing_BinaryImageParserBase">BinaryImageParserBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_BPAPDCstream_FrameParser_ProtocolUsesSyncBytes">ProtocolUsesSyncBytes</a></td><td>
Gets flag that determines if this protocol parsing implementation uses synchronization bytes.
 (Overrides <a href="P_GSF_Parsing_BinaryImageParserBase_ProtocolUsesSyncBytes">BinaryImageParserBase.ProtocolUsesSyncBytes</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Parsing_MultiSourceFrameImageParserBase_3_QueuedBuffers">QueuedBuffers</a></td><td>
Gets the total number of buffers that are currently queued for processing, if any.
 (Inherited from <a href="T_GSF_Parsing_MultiSourceFrameImageParserBase_3">MultiSourceFrameImageParserBase(TSourceIdentifier, TTypeIdentifier, TOutputType)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Parsing_FrameImageParserBase_2_QueuedOutputs">QueuedOutputs</a></td><td>
Gets the total number of parsed outputs that are currently queued for publication, if any.
 (Inherited from <a href="T_GSF_Parsing_FrameImageParserBase_2">FrameImageParserBase(TTypeIdentifier, TOutputType)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7c9eh21k" target="_blank">ReadTimeout</a></td><td>
Gets or sets a value, in miliseconds, that determines how long the stream will attempt to read before timing out.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_FrameParserBase_1_RedundantFramesPerPacket">RedundantFramesPerPacket</a></td><td>
Gets the number of redundant frames in each packet.
 (Inherited from <a href="T_GSF_PhasorProtocols_FrameParserBase_1">FrameParserBase(TFrameIdentifier)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_BPAPDCstream_FrameParser_RefreshConfigurationFileOnChange">RefreshConfigurationFileOnChange</a></td><td>
Gets or sets flag that determines if configuration file is automatically reloaded when it has changed on disk.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Parsing_BinaryImageParserBase_RunTime">RunTime</a></td><td>
Gets the total amount of time, in seconds, that the <a href="T_GSF_Parsing_BinaryImageParserBase">BinaryImageParserBase</a> has been active.
 (Inherited from <a href="T_GSF_Parsing_BinaryImageParserBase">BinaryImageParserBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_BPAPDCstream_FrameParser_Status">Status</a></td><td>
Gets current descriptive status of the <a href="T_GSF_PhasorProtocols_BPAPDCstream_FrameParser">FrameParser</a>.
 (Overrides <a href="P_GSF_PhasorProtocols_FrameParserBase_1_Status">FrameParserBase(TFrameIdentifier).Status</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Parsing_BinaryImageParserBase_TotalProcessedBuffers">TotalProcessedBuffers</a></td><td>
Gets the total number of buffer images processed so far.
 (Inherited from <a href="T_GSF_Parsing_BinaryImageParserBase">BinaryImageParserBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_FrameParserBase_1_TrustHeaderLength">TrustHeaderLength</a></td><td>
Gets or sets flag that determines if header lengths should be trusted over parsed byte count.
 (Inherited from <a href="T_GSF_PhasorProtocols_FrameParserBase_1">FrameParserBase(TFrameIdentifier)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_BPAPDCstream_FrameParser_UsePhasorDataFileFormat">UsePhasorDataFileFormat</a></td><td>
Gets or sets flag that determines if source data is in the Phasor Data File Format (i.e., a DST file).</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_PhasorProtocols_FrameParserBase_1_ValidateCommandFrameCheckSum">ValidateCommandFrameCheckSum</a></td><td>
Gets flag based on <a href="P_GSF_PhasorProtocols_FrameParserBase_1_CheckSumValidationFrameTypes">CheckSumValidationFrameTypes</a> property that determines if command frames are selected for check-sum validation.
 (Inherited from <a href="T_GSF_PhasorProtocols_FrameParserBase_1">FrameParserBase(TFrameIdentifier)</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_PhasorProtocols_FrameParserBase_1_ValidateConfigurationFrameCheckSum">ValidateConfigurationFrameCheckSum</a></td><td>
Gets flag based on <a href="P_GSF_PhasorProtocols_FrameParserBase_1_CheckSumValidationFrameTypes">CheckSumValidationFrameTypes</a> property that determines if configuration frames are selected for check-sum validation.
 (Inherited from <a href="T_GSF_PhasorProtocols_FrameParserBase_1">FrameParserBase(TFrameIdentifier)</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_PhasorProtocols_FrameParserBase_1_ValidateDataFrameCheckSum">ValidateDataFrameCheckSum</a></td><td>
Gets flag based on <a href="P_GSF_PhasorProtocols_FrameParserBase_1_CheckSumValidationFrameTypes">CheckSumValidationFrameTypes</a> property that determines if data frames are selected for check-sum validation.
 (Inherited from <a href="T_GSF_PhasorProtocols_FrameParserBase_1">FrameParserBase(TFrameIdentifier)</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_PhasorProtocols_FrameParserBase_1_ValidateHeaderFrameCheckSum">ValidateHeaderFrameCheckSum</a></td><td>
Gets flag based on <a href="P_GSF_PhasorProtocols_FrameParserBase_1_CheckSumValidationFrameTypes">CheckSumValidationFrameTypes</a> property that determines if header frames are selected for check-sum validation.
 (Inherited from <a href="T_GSF_PhasorProtocols_FrameParserBase_1">FrameParserBase(TFrameIdentifier)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/47k15968" target="_blank">WriteTimeout</a></td><td>
Gets or sets a value, in miliseconds, that determines how long the stream will attempt to write before timing out.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>.)</td></tr></table>&nbsp;
<a href="#frameparser-properties">Back to Top</a>

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_BPAPDCstream_FrameParser">FrameParser Class</a><br /><a href="N_GSF_PhasorProtocols_BPAPDCstream">GSF.PhasorProtocols.BPAPDCstream Namespace</a><br />