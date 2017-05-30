# IServiceBusService Methods
 

The <a href="T_GSF_ServiceBus_IServiceBusService">IServiceBusService</a> type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/es4s3w1d" target="_blank">Dispose</a></td><td>
Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged resources.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ServiceBus_IServiceBusService_GetClients">GetClients</a></td><td>
Gets a list of all clients connected to the <a href="T_GSF_ServiceBus_ServiceBusService">ServiceBusService</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ServiceBus_IServiceBusService_GetLatestMessage">GetLatestMessage</a></td><td>
Gets the latest <a href="T_GSF_ServiceBus_Message">Message</a> distributed to the subscribers of the specified *topic*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ServiceBus_IServiceBusService_GetQueues">GetQueues</a></td><td>
Gets a list of all <a href="T_GSF_ServiceBus_MessageType">Queue</a>s registered on the <a href="T_GSF_ServiceBus_ServiceBusService">ServiceBusService</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ServiceBus_IServiceBusService_GetTopics">GetTopics</a></td><td>
Gets a list of all <a href="T_GSF_ServiceBus_MessageType">Topic</a>s registered on the <a href="T_GSF_ServiceBus_ServiceBusService">ServiceBusService</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ISupportLifecycle_Initialize">Initialize</a></td><td>
Initializes the state of the object.
 (Inherited from <a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Configuration_IPersistSettings_LoadSettings">LoadSettings</a></td><td>
Loads saved settings from the config file.
 (Inherited from <a href="T_GSF_Configuration_IPersistSettings">IPersistSettings</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ServiceBus_IServiceBusService_Publish">Publish</a></td><td>
Sends the *message* to the <a href="T_GSF_ServiceBus_ServiceBusService">ServiceBusService</a> for distribution amongst its registered consumers.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ServiceBus_IServiceBusService_Register">Register</a></td><td>
Registers with the <a href="T_GSF_ServiceBus_ServiceBusService">ServiceBusService</a> to produce or consume <a href="T_GSF_ServiceBus_Message">Message</a>s.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Configuration_IPersistSettings_SaveSettings">SaveSettings</a></td><td>
Saves settings to the config file.
 (Inherited from <a href="T_GSF_Configuration_IPersistSettings">IPersistSettings</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ServiceBus_IServiceBusService_Unregister">Unregister</a></td><td>
Unregisters a previous registration with the <a href="T_GSF_ServiceBus_ServiceBusService">ServiceBusService</a> to produce or consume <a href="T_GSF_ServiceBus_Message">Message</a>s</td></tr></table>&nbsp;
<a href="#iservicebusservice-methods">Back to Top</a>

## See Also


#### Reference
<a href="T_GSF_ServiceBus_IServiceBusService">IServiceBusService Interface</a><br /><a href="N_GSF_ServiceBus">GSF.ServiceBus Namespace</a><br />