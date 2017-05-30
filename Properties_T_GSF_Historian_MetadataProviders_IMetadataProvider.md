# IMetadataProvider Properties
 

The <a href="T_GSF_Historian_MetadataProviders_IMetadataProvider">IMetadataProvider</a> type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Adapters_IAdapter_Domain">Domain</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/w124b5fa" target="_blank">AppDomain</a> in which the <a href="T_GSF_Adapters_IAdapter">IAdapter</a> is executing.
 (Inherited from <a href="T_GSF_Adapters_IAdapter">IAdapter</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ISupportLifecycle_Enabled">Enabled</a></td><td>
Gets or sets a boolean value that indicates whether the object is enabled.
 (Inherited from <a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Adapters_IAdapter_HostFile">HostFile</a></td><td>
Gets or sets the path to the file where the <a href="T_GSF_Adapters_IAdapter">IAdapter</a> is housed.
 (Inherited from <a href="T_GSF_Adapters_IAdapter">IAdapter</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ISupportLifecycle_IsDisposed">IsDisposed</a></td><td>
Gets a flag that indicates whether the object has been disposed.
 (Inherited from <a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Adapters_IAdapter_MemoryUsage">MemoryUsage</a></td><td>
Gets the memory utilization of the <a href="T_GSF_Adapters_IAdapter">IAdapter</a> in bytes if executing in a separate <a href="http://msdn2.microsoft.com/en-us/library/w124b5fa" target="_blank">AppDomain</a>, otherwise <a href="http://msdn2.microsoft.com/en-us/library/c8481tka" target="_blank">NaN</a>.
 (Inherited from <a href="T_GSF_Adapters_IAdapter">IAdapter</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_MetadataProviders_IMetadataProvider_Metadata">Metadata</a></td><td>
Gets or sets the <a href="T_GSF_Historian_Files_MetadataFile">MetadataFile</a> to be refreshed by the metadata provider.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IProvideStatus_Name">Name</a></td><td>
Gets the name of the object providing status information.
 (Inherited from <a href="T_GSF_IProvideStatus">IProvideStatus</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Configuration_IPersistSettings_PersistSettings">PersistSettings</a></td><td>
Determines whether the object settings are to be persisted to the config file.
 (Inherited from <a href="T_GSF_Configuration_IPersistSettings">IPersistSettings</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Adapters_IAdapter_ProcessorUsage">ProcessorUsage</a></td><td>
Gets the % processor utilization of the <a href="T_GSF_Adapters_IAdapter">IAdapter</a> if executing in a separate <a href="http://msdn2.microsoft.com/en-us/library/w124b5fa" target="_blank">AppDomain</a> otherwise <a href="http://msdn2.microsoft.com/en-us/library/c8481tka" target="_blank">NaN</a>.
 (Inherited from <a href="T_GSF_Adapters_IAdapter">IAdapter</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_MetadataProviders_IMetadataProvider_RefreshInterval">RefreshInterval</a></td><td>
Gets or sets the number of minutes at which the <a href="P_GSF_Historian_MetadataProviders_IMetadataProvider_Metadata">Metadata</a> if to be refreshed automatically.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_MetadataProviders_IMetadataProvider_RefreshTimeout">RefreshTimeout</a></td><td>
Gets or sets the number of seconds to wait for the <a href="M_GSF_Historian_MetadataProviders_IMetadataProvider_Refresh">Refresh()</a> to complete.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Configuration_IPersistSettings_SettingsCategory">SettingsCategory</a></td><td>
Gets or sets the category name under which the object settings are persisted in the config file.
 (Inherited from <a href="T_GSF_Configuration_IPersistSettings">IPersistSettings</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IProvideStatus_Status">Status</a></td><td>
Gets the current status details about object providing status information.
 (Inherited from <a href="T_GSF_IProvideStatus">IProvideStatus</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Adapters_IAdapter_TypeName">TypeName</a></td><td>
Gets or sets the text representation of the <a href="T_GSF_Adapters_IAdapter">IAdapter</a>'s <a href="P_GSF_Adapters_IAdapter_TypeName">TypeName</a>.
 (Inherited from <a href="T_GSF_Adapters_IAdapter">IAdapter</a>.)</td></tr></table>&nbsp;
<a href="#imetadataprovider-properties">Back to Top</a>

## See Also


#### Reference
<a href="T_GSF_Historian_MetadataProviders_IMetadataProvider">IMetadataProvider Interface</a><br /><a href="N_GSF_Historian_MetadataProviders">GSF.Historian.MetadataProviders Namespace</a><br />