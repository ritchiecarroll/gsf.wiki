# StateRecord Properties
 

The <a href="T_GSF_Historian_Files_StateRecord">StateRecord</a> type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_StateRecord_ActiveDataBlockIndex">ActiveDataBlockIndex</a></td><td>
Gets or sets the 0-based index of the active <a href="T_GSF_Historian_Files_ArchiveDataBlock">ArchiveDataBlock</a> for the <a href="P_GSF_Historian_Files_StateRecord_HistorianID">HistorianID</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_StateRecord_ActiveDataBlockSlot">ActiveDataBlockSlot</a></td><td>
Gets or sets the next slot position in the active <a href="T_GSF_Historian_Files_ArchiveDataBlock">ArchiveDataBlock</a> for the <a href="P_GSF_Historian_Files_StateRecord_HistorianID">HistorianID</a> where data can be written.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_StateRecord_ArchivedData">ArchivedData</a></td><td>
Gets or sets the most recently archived <a href="T_GSF_Historian_Files_StateRecordDataPoint">StateRecordDataPoint</a> for the <a href="P_GSF_Historian_Files_StateRecord_HistorianID">HistorianID</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_StateRecord_BinaryLength">BinaryLength</a></td><td>
Gets the length of the <a href="T_GSF_Historian_Files_StateRecord">StateRecord</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_StateRecord_CurrentData">CurrentData</a></td><td>
Gets or sets the most current <a href="T_GSF_Historian_Files_StateRecordDataPoint">StateRecordDataPoint</a> received for the <a href="P_GSF_Historian_Files_StateRecord_HistorianID">HistorianID</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_StateRecord_HistorianID">HistorianID</a></td><td>
Gets the historian identifier of <a href="T_GSF_Historian_Files_StateRecord">StateRecord</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_StateRecord_PreviousData">PreviousData</a></td><td>
Gets or sets the previous <a href="T_GSF_Historian_Files_StateRecordDataPoint">StateRecordDataPoint</a> received for the <a href="P_GSF_Historian_Files_StateRecord_HistorianID">HistorianID</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_StateRecord_Slope1">Slope1</a></td><td>
Gets or sets slope #1 used in the piece-wise linear compression of data.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_StateRecord_Slope2">Slope2</a></td><td>
Gets or sets slope #2 used in the piece-wise linear compression of data.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_StateRecord_Summary">Summary</a></td><td>
Gets the <a href="T_GSF_Historian_Files_StateRecordSummary">StateRecordSummary</a> object for <a href="T_GSF_Historian_Files_StateRecord">StateRecord</a>.</td></tr></table>&nbsp;
<a href="#staterecord-properties">Back to Top</a>

## See Also


#### Reference
<a href="T_GSF_Historian_Files_StateRecord">StateRecord Class</a><br /><a href="N_GSF_Historian_Files">GSF.Historian.Files Namespace</a><br />