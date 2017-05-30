# InterprocessCache Properties
 

The <a href="T_GSF_IO_InterprocessCache">InterprocessCache</a> type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IO_InterprocessCache_AutoSave">AutoSave</a></td><td>
Gets or sets flag that determines if <a href="T_GSF_IO_InterprocessCache">InterprocessCache</a> should automatically initiate a save when <a href="P_GSF_IO_InterprocessCache_FileData">FileData</a> has been updated.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IO_InterprocessCache_FileData">FileData</a></td><td>
Gets or sets file data for the cache to be saved or that has been loaded.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IO_InterprocessCache_FileName">FileName</a></td><td>
Path and file name for the cache needing inter-process synchronization.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IO_InterprocessCache_MaximumConcurrentLocks">MaximumConcurrentLocks</a></td><td>
Gets the maximum concurrent reader locks allowed.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IO_InterprocessCache_MaximumRetryAttempts">MaximumRetryAttempts</a></td><td>
Maximum retry attempts allowed for loading or saving cache file data.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IO_InterprocessCache_ReloadOnChange">ReloadOnChange</a></td><td>
Gets or sets flag that enables system to monitor for changes in <a href="P_GSF_IO_InterprocessCache_FileName">FileName</a> and automatically reload <a href="P_GSF_IO_InterprocessCache_FileData">FileData</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IO_InterprocessCache_RetryDelayInterval">RetryDelayInterval</a></td><td>
Wait interval, in milliseconds, before retrying load or save of cache file data.</td></tr></table>&nbsp;
<a href="#interprocesscache-properties">Back to Top</a>

## See Also


#### Reference
<a href="T_GSF_IO_InterprocessCache">InterprocessCache Class</a><br /><a href="N_GSF_IO">GSF.IO Namespace</a><br />