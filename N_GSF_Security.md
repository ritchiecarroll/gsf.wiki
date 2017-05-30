# GSF.Security Namespace
 

Contains fundamental classes that define the security framework for role-based security.


## Classes
&nbsp;<table><tr><th></th><th>Class</th><th>Description</th></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Security_AdoSecurityCache">AdoSecurityCache</a></td><td>
Represents a secured inter-process cache for the security context needed by the <a href="T_GSF_Security_AdoSecurityProvider">AdoSecurityProvider</a>.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")![Code example](media/CodeExample.png "Code example")</td><td><a href="T_GSF_Security_AdoSecurityProvider">AdoSecurityProvider</a></td><td>
Represents an <a href="T_GSF_Security_ISecurityProvider">ISecurityProvider</a> that uses ADO.NET data source (SQL Server, MySQL, Oracle, etc.) for its backend data store and authenticates internal users against Active Directory and external users against the database.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")![Code example](media/CodeExample.png "Code example")</td><td><a href="T_GSF_Security_LdapSecurityProvider">LdapSecurityProvider</a></td><td>
Represents an <a href="T_GSF_Security_ISecurityProvider">ISecurityProvider</a> that uses Active Directory for its backend data store and credential authentication.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Security_RestrictAccessAttribute">RestrictAccessAttribute</a></td><td>
Represents an <a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_blank">Attribute</a> that can be used restrict access to a class when using role-based security.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Security_SecurityIdentity">SecurityIdentity</a></td><td>
A class that implements <a href="http://msdn2.microsoft.com/en-us/library/cfh703cy" target="_blank">IIdentity</a> interface to facilitate custom role-based security.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Security_SecurityPrincipal">SecurityPrincipal</a></td><td>
A class that implements <a href="http://msdn2.microsoft.com/en-us/library/f8kt7fb8" target="_blank">IPrincipal</a> interface to facilitate custom role-based security.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")![Code example](media/CodeExample.png "Code example")</td><td><a href="T_GSF_Security_SecurityProviderBase">SecurityProviderBase</a></td><td>
Base class for a provider of role-based security in applications.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Security_SecurityProviderCache">SecurityProviderCache</a></td><td>
A helper class that manages the caching of <a href="T_GSF_Security_ISecurityProvider">ISecurityProvider</a>s.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Security_SecurityProviderUtility">SecurityProviderUtility</a></td><td>
A helper class containing methods used in the implementation of role-based security.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Security_UserData">UserData</a></td><td>
A serializable class that contains information about a user defined in the security data store.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Security_UserDataCache">UserDataCache</a></td><td>
Represents a secured inter-process cache for a <a href="http://msdn2.microsoft.com/en-us/library/xfhwa508" target="_blank">Dictionary(TKey, TValue)</a> of serialized <a href="T_GSF_Security_UserData">UserData</a>.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Security_UserRoleCache">UserRoleCache</a></td><td>
Represents a secured inter-process cache for a <a href="http://msdn2.microsoft.com/en-us/library/xfhwa508" target="_blank">Dictionary(TKey, TValue)</a> of serialized user role information.</td></tr></table>

## Interfaces
&nbsp;<table><tr><th></th><th>Interface</th><th>Description</th></tr><tr><td>![Public interface](media/pubinterface.gif "Public interface")</td><td><a href="T_GSF_Security_ISecurityProvider">ISecurityProvider</a></td><td>
Defines a provider of role-based security in applications.</td></tr></table>

## Delegates
&nbsp;<table><tr><th></th><th>Delegate</th><th>Description</th></tr><tr><td>![Public delegate](media/pubdelegate.gif "Public delegate")</td><td><a href="T_GSF_Security_LogEventFunctionSignature">LogEventFunctionSignature</a></td><td>
Defines the function signature delegate used for logging events from the <a href="T_GSF_Security_ISecurityProvider">ISecurityProvider</a>.</td></tr></table>&nbsp;
