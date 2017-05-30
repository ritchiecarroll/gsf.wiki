# RegistrationInfo Fields
 

The <a href="T_GSF_ServiceBus_RegistrationInfo">RegistrationInfo</a> type exposes the following members.


## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_ServiceBus_RegistrationInfo_Consumers">Consumers</a></td><td>
Gets or sets the list of clients consuming the <a href="T_GSF_ServiceBus_Message">Message</a>s.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_ServiceBus_RegistrationInfo_ConsumersLock">ConsumersLock</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/bb300132" target="_blank">ReaderWriterLockSlim</a> to be used for synchronized access to <a href="F_GSF_ServiceBus_RegistrationInfo_Consumers">Consumers</a>.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_ServiceBus_RegistrationInfo_LatestMessage">LatestMessage</a></td><td>
Gets or sets the latest <a href="T_GSF_ServiceBus_Message">Message</a> distributed to the subscribers.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_ServiceBus_RegistrationInfo_MessageName">MessageName</a></td><td>
Gets or sets the name for <a href="T_GSF_ServiceBus_Message">Message</a>s being produced/consumed.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_ServiceBus_RegistrationInfo_MessagesProcessed">MessagesProcessed</a></td><td>
Gets or sets the total number of <a href="T_GSF_ServiceBus_Message">Message</a>s distributed.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_ServiceBus_RegistrationInfo_MessagesReceived">MessagesReceived</a></td><td>
Gets or sets the total number of <a href="T_GSF_ServiceBus_Message">Message</a>s received.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_ServiceBus_RegistrationInfo_MessageType">MessageType</a></td><td>
Gets or sets the type for <a href="T_GSF_ServiceBus_Message">Message</a>s being produced/consumed.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_ServiceBus_RegistrationInfo_Producers">Producers</a></td><td>
Gets or sets the list of clients producing the <a href="T_GSF_ServiceBus_Message">Message</a>s.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_ServiceBus_RegistrationInfo_ProducersLock">ProducersLock</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/bb300132" target="_blank">ReaderWriterLockSlim</a> to be used for synchronized access to <a href="F_GSF_ServiceBus_RegistrationInfo_Producers">Producers</a>.</td></tr></table>&nbsp;
<a href="#registrationinfo-fields">Back to Top</a>

## See Also


#### Reference
<a href="T_GSF_ServiceBus_RegistrationInfo">RegistrationInfo Class</a><br /><a href="N_GSF_ServiceBus">GSF.ServiceBus Namespace</a><br />