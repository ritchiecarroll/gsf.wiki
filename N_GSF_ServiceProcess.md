# GSF.ServiceProcess Namespace
 

Contains classes used to simplify and standardize development and operation of Windows services that are remotely manageable.


## Classes
&nbsp;<table><tr><th></th><th>Class</th><th>Description</th></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_ServiceProcess_ClientHelper">ClientHelper</a></td><td>
Component that provides client-side functionality to <a href="T_GSF_ServiceProcess_ServiceHelper">ServiceHelper</a>.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_ServiceProcess_ClientInfo">ClientInfo</a></td><td>
Represents information about a client using <a href="T_GSF_ServiceProcess_ClientHelper">ClientHelper</a> for connecting to a Windows Service that uses <a href="T_GSF_ServiceProcess_ServiceHelper">ServiceHelper</a>.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_ServiceProcess_ClientRequest">ClientRequest</a></td><td>
Represents a request sent by <a href="T_GSF_ServiceProcess_ClientHelper">ClientHelper</a> to <a href="T_GSF_ServiceProcess_ServiceHelper">ServiceHelper</a>.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_ServiceProcess_ClientRequestHandler">ClientRequestHandler</a></td><td>
Represents a handler for <a href="T_GSF_ServiceProcess_ClientRequest">ClientRequest</a>s sent by <a href="T_GSF_ServiceProcess_ClientHelper">ClientHelper</a>.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_ServiceProcess_ClientRequestInfo">ClientRequestInfo</a></td><td>
Represents information about a <a href="T_GSF_ServiceProcess_ClientRequest">ClientRequest</a> sent by <a href="T_GSF_ServiceProcess_ClientHelper">ClientHelper</a>.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_ServiceProcess_ErrorHandlerException">ErrorHandlerException</a></td><td>
A special exception thrown by error handlers.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_ServiceProcess_ServiceHelper">ServiceHelper</a></td><td>
Component that provides added functionality to a Windows Service.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_ServiceProcess_ServiceInstallerEx">ServiceInstallerEx</a></td><td>
Defines an extended service installer class that can define service failure actions at install time.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_ServiceProcess_ServiceMonitorBase">ServiceMonitorBase</a></td><td>
Base class for service monitors.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_ServiceProcess_ServiceMonitors">ServiceMonitors</a></td><td>
Adapter loader that loads implementations of <a href="T_GSF_ServiceProcess_IServiceMonitor">IServiceMonitor</a> and delegates messages to the enabled monitors.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_ServiceProcess_ServiceProcess">ServiceProcess</a></td><td>
Represents a process that executes asynchronously inside a <a href="T_GSF_ServiceProcess_ServiceHelper">ServiceHelper</a>.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_ServiceProcess_ServiceResponse">ServiceResponse</a></td><td>
Represents a response sent by the <a href="T_GSF_ServiceProcess_ServiceHelper">ServiceHelper</a> to a <a href="T_GSF_ServiceProcess_ClientRequest">ClientRequest</a> from the <a href="T_GSF_ServiceProcess_ClientHelper">ClientHelper</a>.</td></tr></table>

## Interfaces
&nbsp;<table><tr><th></th><th>Interface</th><th>Description</th></tr><tr><td>![Public interface](media/pubinterface.gif "Public interface")</td><td><a href="T_GSF_ServiceProcess_IServiceMonitor">IServiceMonitor</a></td><td>
Interface for an adapter that monitors the health of a service.</td></tr></table>

## Enumerations
&nbsp;<table><tr><th></th><th>Enumeration</th><th>Description</th></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_GSF_ServiceProcess_RecoverAction">RecoverAction</a></td><td>
Defines the recover action to be performed upon service failure.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_GSF_ServiceProcess_ServiceProcessState">ServiceProcessState</a></td><td>
Indicates the current state of <a href="T_GSF_ServiceProcess_ServiceProcess">ServiceProcess</a>.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_GSF_ServiceProcess_ServiceState">ServiceState</a></td><td>
Indicates the state of a Windows Service.</td></tr></table>&nbsp;
