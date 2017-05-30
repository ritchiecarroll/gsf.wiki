# WaveFile Properties
 

The <a href="T_GSF_Media_WaveFile">WaveFile</a> type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Media_WaveFile_AmplitudeScalar">AmplitudeScalar</a></td><td>
Returns the amplitude scalar for the given bits per sample of the WaveFile (i.e., maximum value for given <a href="P_GSF_Media_WaveFile_BitsPerSample">BitsPerSample</a>).</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Media_WaveFile_AudioFormat">AudioFormat</a></td><td>
Gets or sets audio format used by the <a href="T_GSF_Media_WaveFile">WaveFile</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Media_WaveFile_AudioLength">AudioLength</a></td><td>
Gets calculated audio length.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Media_WaveFile_BitsPerSample">BitsPerSample</a></td><td>
Gets or sets number of bits-per-sample in the <a href="T_GSF_Media_WaveFile">WaveFile</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Media_WaveFile_BlockAlignment">BlockAlignment</a></td><td>
Gets or sets the block size of a complete sample of data (i.e., samples for all channels of data at one instant in time).</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Media_WaveFile_ByteRate">ByteRate</a></td><td>
Gets or sets the byte rate used for buffer estimation.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Media_WaveFile_Channels">Channels</a></td><td>
Gets or sets number of audio channels in the <a href="T_GSF_Media_WaveFile">WaveFile</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Media_WaveFile_DataChunk">DataChunk</a></td><td>
Gets or sets the <a href="T_GSF_Media_WaveDataChunk">WaveDataChunk</a> of this <a href="T_GSF_Media_WaveFile">WaveFile</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Media_WaveFile_ExtraParameters">ExtraParameters</a></td><td>
Gets or sets any extra parameters defined in the format header of the <a href="T_GSF_Media_WaveFile">WaveFile</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Media_WaveFile_ExtraParametersSize">ExtraParametersSize</a></td><td>
Gets the size of the <a href="P_GSF_Media_WaveFile_ExtraParameters">ExtraParameters</a> buffer, if defined.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Media_WaveFile_FormatChunk">FormatChunk</a></td><td>
Gets or sets the <a href="T_GSF_Media_WaveFormatChunk">WaveFormatChunk</a> of this <a href="T_GSF_Media_WaveFile">WaveFile</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Media_WaveFile_HeaderChunk">HeaderChunk</a></td><td>
Gets or sets the <a href="T_GSF_Media_RiffHeaderChunk">RiffHeaderChunk</a> of this <a href="T_GSF_Media_WaveFile">WaveFile</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Media_WaveFile_InfoChunk">InfoChunk</a></td><td>
Gets the <a href="T_GSF_Media_ListInfoChunk">ListInfoChunk</a> of this <a href="T_GSF_Media_WaveFile">WaveFile</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Media_WaveFile_InfoStrings">InfoStrings</a></td><td>
Gets list of info strings available in this <a href="T_GSF_Media_WaveFile">WaveFile</a> if any were available during load; otherwise an empty dictionary.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Media_WaveFile_SampleBlocks">SampleBlocks</a></td><td>
Accesses each individual block of sample data indexed by time.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Media_WaveFile_SampleRate">SampleRate</a></td><td>
Gets or sets the sample rate (i.e., the number of samples per second) defined in the <a href="T_GSF_Media_WaveFile">WaveFile</a>.</td></tr></table>&nbsp;
<a href="#wavefile-properties">Back to Top</a>

## See Also


#### Reference
<a href="T_GSF_Media_WaveFile">WaveFile Class</a><br /><a href="N_GSF_Media">GSF.Media Namespace</a><br />