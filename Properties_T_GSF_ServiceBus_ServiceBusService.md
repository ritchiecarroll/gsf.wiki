# ServiceBusService Properties
 

The <a href="T_GSF_ServiceBus_ServiceBusService">ServiceBusService</a> type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceModel_SelfHostingService_AllowCrossDomainAccess">AllowCrossDomainAccess</a></td><td>
Gets or sets flag that indicates if web services will enable cross-domain access for Silverlight and Flash applications.
 (Inherited from <a href="T_GSF_ServiceModel_SelfHostingService">SelfHostingService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceModel_SelfHostingService_AllowedDomainList">AllowedDomainList</a></td><td>
Gets or sets comma separated list of allowed domains when <a href="P_GSF_ServiceModel_SelfHostingService_AllowCrossDomainAccess">AllowCrossDomainAccess</a> is `true`. Use * for domain wildcards, e.g., *.consoto.com.
 (Inherited from <a href="T_GSF_ServiceModel_SelfHostingService">SelfHostingService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceModel_SelfHostingService_AutomaticFormatSelectionEnabled">AutomaticFormatSelectionEnabled</a></td><td>
Gets or sets a value that determines if automatic format selection is enabled for Web HTTP bindings.
 (Inherited from <a href="T_GSF_ServiceModel_SelfHostingService">SelfHostingService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceBus_ServiceBusService_BufferThreshold">BufferThreshold</a></td><td>
Gets or sets the maximum number of <a href="T_GSF_ServiceBus_Message">Message</a>s that can be buffered for distribution by the <a href="T_GSF_ServiceBus_ServiceBusService">ServiceBusService</a> before the the oldest buffered <a href="T_GSF_ServiceBus_Message">Message</a>s are discarded to keep memory consumption in check by avoiding <a href="T_GSF_ServiceBus_Message">Message</a> flooding.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceModel_SelfHostingService_ContractInterface">ContractInterface</a></td><td>
Gets or sets the <a href="http://msdn2.microsoft.com/en-us/library/72cf9k85" target="_blank">FullName</a> of the contract interface implemented by the web service.
 (Inherited from <a href="T_GSF_ServiceModel_SelfHostingService">SelfHostingService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceModel_SelfHostingService_DefaultOutgoingRequestFormat">DefaultOutgoingRequestFormat</a></td><td>
Gets and sets the default outgoing request format for Web HTTP bindings.
 (Inherited from <a href="T_GSF_ServiceModel_SelfHostingService">SelfHostingService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceModel_SelfHostingService_DefaultOutgoingResponseFormat">DefaultOutgoingResponseFormat</a></td><td>
Gets and sets the default outgoing response format for Web HTTP bindings.
 (Inherited from <a href="T_GSF_ServiceModel_SelfHostingService">SelfHostingService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Adapters_Adapter_Domain">Domain</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/w124b5fa" target="_blank">AppDomain</a> in which the <a href="T_GSF_Adapters_Adapter">Adapter</a> is executing.
 (Inherited from <a href="T_GSF_Adapters_Adapter">Adapter</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceBus_ServiceBusService_Enabled">Enabled</a></td><td>
Gets or sets a boolean value that indicates whether the <a href="T_GSF_ServiceBus_ServiceBusService">ServiceBusService</a> is currently enabled.
 (Overrides <a href="P_GSF_ServiceModel_SelfHostingService_Enabled">SelfHostingService.Enabled</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceModel_SelfHostingService_Endpoints">Endpoints</a></td><td>
Gets or sets a semicolon delimited list of URIs where the web service can be accessed.
 (Inherited from <a href="T_GSF_ServiceModel_SelfHostingService">SelfHostingService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceModel_SelfHostingService_FaultExceptionEnabled">FaultExceptionEnabled</a></td><td>
Gets or sets the flag that specifies whether a FaultException is generated when an internal server error(HTTP status code: 500) occurs for Web HTTP bindings.
 (Inherited from <a href="T_GSF_ServiceModel_SelfHostingService">SelfHostingService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Adapters_Adapter_HostFile">HostFile</a></td><td>
Gets or sets the path to the file where the <a href="T_GSF_Adapters_Adapter">Adapter</a> is housed.
 (Inherited from <a href="T_GSF_Adapters_Adapter">Adapter</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Adapters_Adapter_IsDisposed">IsDisposed</a></td><td>
Gets a flag that indicates whether the object has been disposed.
 (Inherited from <a href="T_GSF_Adapters_Adapter">Adapter</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceModel_SelfHostingService_JsonFaultHandlingEnabled">JsonFaultHandlingEnabled</a></td><td>
Gets or sets a value that determines if JSON formatted fault messages should be returned during exceptions.
 (Inherited from <a href="T_GSF_ServiceModel_SelfHostingService">SelfHostingService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Adapters_Adapter_MemoryUsage">MemoryUsage</a></td><td>
Gets the memory utilization of the <a href="T_GSF_Adapters_Adapter">Adapter</a> in bytes if executing in a separate <a href="http://msdn2.microsoft.com/en-us/library/w124b5fa" target="_blank">AppDomain</a>, otherwise <a href="http://msdn2.microsoft.com/en-us/library/c8481tka" target="_blank">NaN</a>.
 (Inherited from <a href="T_GSF_Adapters_Adapter">Adapter</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Adapters_Adapter_Name">Name</a></td><td>
Gets the unique identifier of the <a href="T_GSF_Adapters_Adapter">Adapter</a>.
 (Inherited from <a href="T_GSF_Adapters_Adapter">Adapter</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Adapters_Adapter_PersistSettings">PersistSettings</a></td><td>
Gets or sets a boolean value that indicates whether <a href="T_GSF_Adapters_Adapter">Adapter</a> settings are to be saved to the config file.
 (Inherited from <a href="T_GSF_Adapters_Adapter">Adapter</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceBus_ServiceBusService_ProcessingMode">ProcessingMode</a></td><td>
Gets or sets the <a href="T_GSF_ServiceBus_MessageProcessingMode">MessageProcessingMode</a> used by the <a href="T_GSF_ServiceBus_ServiceBusService">ServiceBusService</a> for processing <a href="T_GSF_ServiceBus_Message">Message</a> distribution.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Adapters_Adapter_ProcessorUsage">ProcessorUsage</a></td><td>
Gets the % processor utilization of the <a href="T_GSF_Adapters_Adapter">Adapter</a> if executing in a separate <a href="http://msdn2.microsoft.com/en-us/library/w124b5fa" target="_blank">AppDomain</a> otherwise <a href="http://msdn2.microsoft.com/en-us/library/c8481tka" target="_blank">NaN</a>.
 (Inherited from <a href="T_GSF_Adapters_Adapter">Adapter</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceModel_SelfHostingService_PublishMetadata">PublishMetadata</a></td><td>
Gets or sets a boolean value that indicates whether web service metadata is to made available at all web service <a href="P_GSF_ServiceModel_SelfHostingService_Endpoints">Endpoints</a>.
 (Inherited from <a href="T_GSF_ServiceModel_SelfHostingService">SelfHostingService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceModel_SelfHostingService_SecurityPolicy">SecurityPolicy</a></td><td>
Gets or sets the <a href="http://msdn2.microsoft.com/en-us/library/72cf9k85" target="_blank">FullName</a> of <a href="http://msdn2.microsoft.com/en-us/library/ms583255" target="_blank">IAuthorizationPolicy</a> to be used for securing all web service <a href="P_GSF_ServiceModel_SelfHostingService_Endpoints">Endpoints</a>.
 (Inherited from <a href="T_GSF_ServiceModel_SelfHostingService">SelfHostingService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceModel_SelfHostingService_ServiceEnabled">ServiceEnabled</a></td><td>
Gets or sets a boolean value that indicates whether the web service is to be enabled at startup.
 (Inherited from <a href="T_GSF_ServiceModel_SelfHostingService">SelfHostingService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceModel_SelfHostingService_ServiceHost">ServiceHost</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/bb515827" target="_blank">WebServiceHost</a> hosting the web service.
 (Inherited from <a href="T_GSF_ServiceModel_SelfHostingService">SelfHostingService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Adapters_Adapter_SettingsCategory">SettingsCategory</a></td><td>
Gets or sets the category under which <a href="T_GSF_Adapters_Adapter">Adapter</a> settings are to be saved to the config file if the <a href="P_GSF_Adapters_Adapter_PersistSettings">PersistSettings</a> property is set to true.
 (Inherited from <a href="T_GSF_Adapters_Adapter">Adapter</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceModel_SelfHostingService_Singleton">Singleton</a></td><td>
Gets or sets a boolean value that indicates whether the <a href="P_GSF_ServiceModel_SelfHostingService_ServiceHost">ServiceHost</a> will use the current instance of the web service for processing requests or base the web service instance creation on <a href="http://msdn2.microsoft.com/en-us/library/ms586708" target="_blank">InstanceContextMode</a> specified in its <a href="http://msdn2.microsoft.com/en-us/library/ms554644" target="_blank">ServiceBehaviorAttribute</a>.
 (Inherited from <a href="T_GSF_ServiceModel_SelfHostingService">SelfHostingService</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceBus_ServiceBusService_Status">Status</a></td><td>
Gets the descriptive status of the <a href="T_GSF_ServiceBus_ServiceBusService">ServiceBusService</a>.
 (Overrides <a href="P_GSF_Adapters_Adapter_Status">Adapter.Status</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Adapters_Adapter_TypeName">TypeName</a></td><td>
Gets or sets the text representation of the <a href="T_GSF_Adapters_Adapter">Adapter</a>'s <a href="P_GSF_Adapters_Adapter_TypeName">TypeName</a>.
 (Inherited from <a href="T_GSF_Adapters_Adapter">Adapter</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceModel_SelfHostingService_WindowsAuthentication">WindowsAuthentication</a></td><td>
Gets or sets a boolean value that indicates whether Windows Authentication is to be enabled.
 (Inherited from <a href="T_GSF_ServiceModel_SelfHostingService">SelfHostingService</a>.)</td></tr></table>&nbsp;
<a href="#servicebusservice-properties">Back to Top</a>

## See Also


#### Reference
<a href="T_GSF_ServiceBus_ServiceBusService">ServiceBusService Class</a><br /><a href="N_GSF_ServiceBus">GSF.ServiceBus Namespace</a><br />