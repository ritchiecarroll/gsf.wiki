# GSF.ServiceModel Namespace
 

Contains classes and interfaces that provide the basic infrastructure for writting web services.


## Classes
&nbsp;<table><tr><th></th><th>Class</th><th>Description</th></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_ServiceModel_JsonFault">JsonFault</a></td><td>
Defines a class for JSON faults.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_ServiceModel_JsonFaultHandler">JsonFaultHandler</a></td><td>
Creates an error handler for encoding errors as JSON responses.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_ServiceModel_JsonFaultWebHttpBehavior">JsonFaultWebHttpBehavior</a></td><td>
Extends <a href="http://msdn2.microsoft.com/en-us/library/bb536047" target="_blank">WebHttpBehavior</a> for JSON error handling.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")![Code example](media/CodeExample.png "Code example")</td><td><a href="T_GSF_ServiceModel_SecurityPolicy">SecurityPolicy</a></td><td>
Represents an <a href="http://msdn2.microsoft.com/en-us/library/ms583255" target="_blank">authorization policy</a> that can be used by WCF services for enabling role-based security.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")![Code example](media/CodeExample.png "Code example")</td><td><a href="T_GSF_ServiceModel_SelfHostingService">SelfHostingService</a></td><td>
A base class for web service that can send and receive data over REST (Representational State Transfer) interface.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_ServiceModel_Service">Service</a></td><td>
Defines helper methods related to WCF-based web services.</td></tr></table>

## Interfaces
&nbsp;<table><tr><th></th><th>Interface</th><th>Description</th></tr><tr><td>![Public interface](media/pubinterface.gif "Public interface")</td><td><a href="T_GSF_ServiceModel_IPolicyRetriever">IPolicyRetriever</a></td><td>
Defines a web service interface to allow policy retrieval for cross-domain access from Silverlight and Flash browser controls.</td></tr><tr><td>![Public interface](media/pubinterface.gif "Public interface")</td><td><a href="T_GSF_ServiceModel_ISelfHostingService">ISelfHostingService</a></td><td>
Defines a web service that can send and receive data over REST (Representational State Transfer) interface.</td></tr></table>&nbsp;
