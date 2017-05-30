# IDataService Properties
 

The <a href="T_GSF_Historian_DataServices_IDataService">IDataService</a> type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_DataServices_IDataService_Archive">Archive</a></td><td>
Gets or sets the <a href="T_GSF_Historian_IArchive">IArchive</a> used by the web service for its data.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceModel_ISelfHostingService_ContractInterface">ContractInterface</a></td><td>
Gets or sets the <a href="http://msdn2.microsoft.com/en-us/library/72cf9k85" target="_blank">FullName</a> of the contract interface implemented by the web service.
 (Inherited from <a href="T_GSF_ServiceModel_ISelfHostingService">ISelfHostingService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Adapters_IAdapter_Domain">Domain</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/w124b5fa" target="_blank">AppDomain</a> in which the <a href="T_GSF_Adapters_IAdapter">IAdapter</a> is executing.
 (Inherited from <a href="T_GSF_Adapters_IAdapter">IAdapter</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ISupportLifecycle_Enabled">Enabled</a></td><td>
Gets or sets a boolean value that indicates whether the object is enabled.
 (Inherited from <a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceModel_ISelfHostingService_Endpoints">Endpoints</a></td><td>
Gets or sets a semicolon delimited list of URIs where the web service can be accessed.
 (Inherited from <a href="T_GSF_ServiceModel_ISelfHostingService">ISelfHostingService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Adapters_IAdapter_HostFile">HostFile</a></td><td>
Gets or sets the path to the file where the <a href="T_GSF_Adapters_IAdapter">IAdapter</a> is housed.
 (Inherited from <a href="T_GSF_Adapters_IAdapter">IAdapter</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ISupportLifecycle_IsDisposed">IsDisposed</a></td><td>
Gets a flag that indicates whether the object has been disposed.
 (Inherited from <a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Adapters_IAdapter_MemoryUsage">MemoryUsage</a></td><td>
Gets the memory utilization of the <a href="T_GSF_Adapters_IAdapter">IAdapter</a> in bytes if executing in a separate <a href="http://msdn2.microsoft.com/en-us/library/w124b5fa" target="_blank">AppDomain</a>, otherwise <a href="http://msdn2.microsoft.com/en-us/library/c8481tka" target="_blank">NaN</a>.
 (Inherited from <a href="T_GSF_Adapters_IAdapter">IAdapter</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IProvideStatus_Name">Name</a></td><td>
Gets the name of the object providing status information.
 (Inherited from <a href="T_GSF_IProvideStatus">IProvideStatus</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Configuration_IPersistSettings_PersistSettings">PersistSettings</a></td><td>
Determines whether the object settings are to be persisted to the config file.
 (Inherited from <a href="T_GSF_Configuration_IPersistSettings">IPersistSettings</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Adapters_IAdapter_ProcessorUsage">ProcessorUsage</a></td><td>
Gets the % processor utilization of the <a href="T_GSF_Adapters_IAdapter">IAdapter</a> if executing in a separate <a href="http://msdn2.microsoft.com/en-us/library/w124b5fa" target="_blank">AppDomain</a> otherwise <a href="http://msdn2.microsoft.com/en-us/library/c8481tka" target="_blank">NaN</a>.
 (Inherited from <a href="T_GSF_Adapters_IAdapter">IAdapter</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceModel_ISelfHostingService_PublishMetadata">PublishMetadata</a></td><td>
Gets or sets a boolean value that indicates whether web service metadata is to made available at all web service <a href="P_GSF_ServiceModel_ISelfHostingService_Endpoints">Endpoints</a>.
 (Inherited from <a href="T_GSF_ServiceModel_ISelfHostingService">ISelfHostingService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceModel_ISelfHostingService_SecurityPolicy">SecurityPolicy</a></td><td>
Gets or sets the <a href="http://msdn2.microsoft.com/en-us/library/72cf9k85" target="_blank">FullName</a> of <a href="http://msdn2.microsoft.com/en-us/library/ms583255" target="_blank">IAuthorizationPolicy</a> to be used for securing all web service <a href="P_GSF_ServiceModel_ISelfHostingService_Endpoints">Endpoints</a>.
 (Inherited from <a href="T_GSF_ServiceModel_ISelfHostingService">ISelfHostingService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceModel_ISelfHostingService_ServiceHost">ServiceHost</a></td><td>
Gets the <a href="P_GSF_ServiceModel_ISelfHostingService_ServiceHost">ServiceHost</a> hosting the web service.
 (Inherited from <a href="T_GSF_ServiceModel_ISelfHostingService">ISelfHostingService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Configuration_IPersistSettings_SettingsCategory">SettingsCategory</a></td><td>
Gets or sets the category name under which the object settings are persisted in the config file.
 (Inherited from <a href="T_GSF_Configuration_IPersistSettings">IPersistSettings</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceModel_ISelfHostingService_Singleton">Singleton</a></td><td>
Gets or sets a boolean value that indicates whether the <a href="P_GSF_ServiceModel_ISelfHostingService_ServiceHost">ServiceHost</a> will use the current instance of the web service for processing requests or base the web service instance creation on <a href="http://msdn2.microsoft.com/en-us/library/ms586708" target="_blank">InstanceContextMode</a> specified in its <a href="http://msdn2.microsoft.com/en-us/library/ms554644" target="_blank">ServiceBehaviorAttribute</a>.
 (Inherited from <a href="T_GSF_ServiceModel_ISelfHostingService">ISelfHostingService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IProvideStatus_Status">Status</a></td><td>
Gets the current status details about object providing status information.
 (Inherited from <a href="T_GSF_IProvideStatus">IProvideStatus</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Adapters_IAdapter_TypeName">TypeName</a></td><td>
Gets or sets the text representation of the <a href="T_GSF_Adapters_IAdapter">IAdapter</a>'s <a href="P_GSF_Adapters_IAdapter_TypeName">TypeName</a>.
 (Inherited from <a href="T_GSF_Adapters_IAdapter">IAdapter</a>.)</td></tr></table>&nbsp;
<a href="#idataservice-properties">Back to Top</a>

## See Also


#### Reference
<a href="T_GSF_Historian_DataServices_IDataService">IDataService Interface</a><br /><a href="N_GSF_Historian_DataServices">GSF.Historian.DataServices Namespace</a><br />