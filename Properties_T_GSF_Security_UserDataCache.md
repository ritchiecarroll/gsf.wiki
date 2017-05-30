# UserDataCache Properties
 

The <a href="T_GSF_Security_UserDataCache">UserDataCache</a> type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IO_InterprocessCache_AutoSave">AutoSave</a></td><td>
Gets or sets flag that determines if <a href="T_GSF_IO_InterprocessCache">InterprocessCache</a> should automatically initiate a save when <a href="P_GSF_IO_InterprocessCache_FileData">FileData</a> has been updated.
 (Inherited from <a href="T_GSF_IO_InterprocessCache">InterprocessCache</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IO_InterprocessCache_FileData">FileData</a></td><td>
Gets or sets file data for the cache to be saved or that has been loaded.
 (Inherited from <a href="T_GSF_IO_InterprocessCache">InterprocessCache</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IO_InterprocessCache_FileName">FileName</a></td><td>
Path and file name for the cache needing inter-process synchronization.
 (Inherited from <a href="T_GSF_IO_InterprocessCache">InterprocessCache</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Security_UserDataCache_Item">Item</a></td><td>
Gets or sets <a href="T_GSF_Security_UserData">UserData</a> for given *loginID*.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IO_InterprocessCache_MaximumConcurrentLocks">MaximumConcurrentLocks</a></td><td>
Gets the maximum concurrent reader locks allowed.
 (Inherited from <a href="T_GSF_IO_InterprocessCache">InterprocessCache</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IO_InterprocessCache_MaximumRetryAttempts">MaximumRetryAttempts</a></td><td>
Maximum retry attempts allowed for loading or saving cache file data.
 (Inherited from <a href="T_GSF_IO_InterprocessCache">InterprocessCache</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Security_UserDataCache_ProviderID">ProviderID</a></td><td>
Gets or sets unique provider ID used to distinguish cached user data that may be different based on provider.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IO_InterprocessCache_ReloadOnChange">ReloadOnChange</a></td><td>
Gets or sets flag that enables system to monitor for changes in <a href="P_GSF_IO_InterprocessCache_FileName">FileName</a> and automatically reload <a href="P_GSF_IO_InterprocessCache_FileData">FileData</a>.
 (Inherited from <a href="T_GSF_IO_InterprocessCache">InterprocessCache</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IO_InterprocessCache_RetryDelayInterval">RetryDelayInterval</a></td><td>
Wait interval, in milliseconds, before retrying load or save of cache file data.
 (Inherited from <a href="T_GSF_IO_InterprocessCache">InterprocessCache</a>.)</td></tr></table>&nbsp;
<a href="#userdatacache-properties">Back to Top</a>

## See Also


#### Reference
<a href="T_GSF_Security_UserDataCache">UserDataCache Class</a><br /><a href="N_GSF_Security">GSF.Security Namespace</a><br />