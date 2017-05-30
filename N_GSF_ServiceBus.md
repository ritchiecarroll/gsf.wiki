# GSF.ServiceBus Namespace
 

Contains WCF web services that facilitate secure inter-process messaging.


## Classes
&nbsp;<table><tr><th></th><th>Class</th><th>Description</th></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_ServiceBus_ClientInfo">ClientInfo</a></td><td>
Represents information about a client connected to the <a href="T_GSF_ServiceBus_ServiceBusService">ServiceBusService</a> to produce/consume <a href="T_GSF_ServiceBus_Message">Message</a>s.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_ServiceBus_Message">Message</a></td><td>
Represents a message that can be used to exchange information between processes using <a href="T_GSF_ServiceBus_ServiceBusService">ServiceBusService</a>.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_ServiceBus_RegistrationInfo">RegistrationInfo</a></td><td>
Represents information about a registration with the <a href="T_GSF_ServiceBus_ServiceBusService">ServiceBusService</a> to produce/consume <a href="T_GSF_ServiceBus_Message">Message</a>s.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_ServiceBus_RegistrationRequest">RegistrationRequest</a></td><td>
Represents a request to register with the <a href="T_GSF_ServiceBus_ServiceBusService">ServiceBusService</a> to produce or consume <a href="T_GSF_ServiceBus_Message">Message</a>s.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")![Code example](media/CodeExample.png "Code example")</td><td><a href="T_GSF_ServiceBus_ServiceBusSecurityPolicy">ServiceBusSecurityPolicy</a></td><td>
Represents an <a href="http://msdn2.microsoft.com/en-us/library/ms583255" target="_blank">authorization policy</a> that can be used for enabling role-based security on <a href="T_GSF_ServiceBus_ServiceBusService">ServiceBusService</a>.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")![Code example](media/CodeExample.png "Code example")</td><td><a href="T_GSF_ServiceBus_ServiceBusService">ServiceBusService</a></td><td>
A service bus for event-based messaging between disjoint systems.</td></tr></table>

## Interfaces
&nbsp;<table><tr><th></th><th>Interface</th><th>Description</th></tr><tr><td>![Public interface](media/pubinterface.gif "Public interface")</td><td><a href="T_GSF_ServiceBus_IServiceBusService">IServiceBusService</a></td><td>
Defines a service bus for event-based messaging between disjoint systems.</td></tr><tr><td>![Public interface](media/pubinterface.gif "Public interface")</td><td><a href="T_GSF_ServiceBus_IServiceBusServiceCallback">IServiceBusServiceCallback</a></td><td>
Defines a callback contract that must be implemented by clients of <a href="T_GSF_ServiceBus_ServiceBusService">ServiceBusService</a> for receiving <a href="T_GSF_ServiceBus_Message">Message</a>s.</td></tr></table>

## Enumerations
&nbsp;<table><tr><th></th><th>Enumeration</th><th>Description</th></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_GSF_ServiceBus_MessageProcessingMode">MessageProcessingMode</a></td><td>
Indicates how the distribution of <a href="T_GSF_ServiceBus_Message">Message</a>s is processed by the <a href="T_GSF_ServiceBus_ServiceBusService">ServiceBusService</a>.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_GSF_ServiceBus_MessageType">MessageType</a></td><td>
Indicates how a <a href="T_GSF_ServiceBus_Message">Message</a> is distributed by the <a href="T_GSF_ServiceBus_ServiceBusService">ServiceBusService</a>.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_GSF_ServiceBus_RegistrationType">RegistrationType</a></td><td>
Indicates the intent of the <a href="T_GSF_ServiceBus_RegistrationRequest">RegistrationRequest</a>.</td></tr></table>&nbsp;
