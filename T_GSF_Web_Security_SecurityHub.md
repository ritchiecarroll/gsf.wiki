# SecurityHub Class
 

Defines a SignalR security hub for managing users, groups and SID management.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/jj890869" target="_blank">Hub</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_Web_Hubs_RecordOperationsHub_1">GSF.Web.Hubs.RecordOperationsHub</a>(SecurityHub)<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;GSF.Web.Security.SecurityHub<br />
**Namespace:**&nbsp;<a href="N_GSF_Web_Security">GSF.Web.Security</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="T_GSF_Web_Security_AuthorizeHubRoleAttribute">AuthorizeHubRoleAttribute</a>]
public class SecurityHub : <a href="T_GSF_Web_Hubs_RecordOperationsHub_1">RecordOperationsHub</a><SecurityHub>
```

**VB**<br />
``` VB
<<a href="T_GSF_Web_Security_AuthorizeHubRoleAttribute">AuthorizeHubRoleAttribute</a>>
Public Class SecurityHub
	Inherits <a href="T_GSF_Web_Hubs_RecordOperationsHub_1">RecordOperationsHub</a>(Of SecurityHub)
```

**C++**<br />
``` C++
[<a href="T_GSF_Web_Security_AuthorizeHubRoleAttribute">AuthorizeHubRoleAttribute</a>]
public ref class SecurityHub : public <a href="T_GSF_Web_Hubs_RecordOperationsHub_1">RecordOperationsHub</a><SecurityHub^>
```

**F#**<br />
``` F#
[<<a href="T_GSF_Web_Security_AuthorizeHubRoleAttribute">AuthorizeHubRoleAttribute</a>>]
type SecurityHub =  
    class
        inherit <a href="T_GSF_Web_Hubs_RecordOperationsHub_1">RecordOperationsHub</a><SecurityHub>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.Web.Security.SecurityHub = function();

Type.createClass(
	'GSF.Web.Security.SecurityHub',
	<a href="T_GSF_Web_Hubs_RecordOperationsHub_1">GSF.Web.Hubs.RecordOperationsHub`1</a>);
```

The SecurityHub type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Security_SecurityHub__ctor">SecurityHub()</a></td><td>
Creates a new SecurityHub.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Security_SecurityHub__ctor_1">SecurityHub(Action(String, UpdateType), Action(Exception))</a></td><td>
Creates a new SecurityHub with the specified logging functions.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Security_SecurityHub__ctor_2">SecurityHub(String, Action(String, UpdateType), Action(Exception))</a></td><td>
Creates a new SecurityHub with the specified <a href="T_GSF_Web_Model_DataContext">DataContext</a> and logging functions.</td></tr></table>&nbsp;
<a href="#securityhub-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/jj908513" target="_blank">Clients</a></td><td>
Gets a dynamic object that represents all clients connected to this hub (not hub instance).
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/jj890869" target="_blank">Hub</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Web_Hubs_RecordOperationsHub_1_ClientScript">ClientScript</a></td><td>
Gets reference to SignalR hub client browser DOM functionality.
 (Inherited from <a href="T_GSF_Web_Hubs_RecordOperationsHub_1">RecordOperationsHub(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Web_Hubs_RecordOperationsHub_1_ConnectionID">ConnectionID</a></td><td>
Gets active connection ID from current hub context or assigns one to use.
 (Inherited from <a href="T_GSF_Web_Hubs_RecordOperationsHub_1">RecordOperationsHub(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/jj908515" target="_blank">Context</a></td><td>
Provides information about the calling client.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/jj890869" target="_blank">Hub</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Web_Hubs_RecordOperationsHub_1_DataContext">DataContext</a></td><td>
Gets <a href="T_GSF_Web_Model_DataContext">DataContext</a> created for this <a href="T_GSF_Web_Hubs_RecordOperationsHub_1">RecordOperationsHub(T)</a> instance.
 (Inherited from <a href="T_GSF_Web_Hubs_RecordOperationsHub_1">RecordOperationsHub(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/jj908516" target="_blank">Groups</a></td><td>
The group manager for this hub instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/jj890869" target="_blank">Hub</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Web_Hubs_RecordOperationsHub_1_RecordOperationsCache">RecordOperationsCache</a></td><td>
Gets <a href="P_GSF_Web_Hubs_IRecordOperationsHub_RecordOperationsCache">RecordOperationsCache</a> for SignalR hub.
 (Inherited from <a href="T_GSF_Web_Hubs_RecordOperationsHub_1">RecordOperationsHub(T)</a>.)</td></tr></table>&nbsp;
<a href="#securityhub-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Security_SecurityHub_AddGroupToRole">AddGroupToRole</a></td><td>
Adds group to a role.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Security_SecurityHub_AddNewSecurityGroup">AddNewSecurityGroup</a></td><td>
Adds a new security group.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Security_SecurityHub_AddNewUserAccount">AddNewUserAccount</a></td><td>
Adds a new user account.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Security_SecurityHub_AddUserToRole">AddUserToRole</a></td><td>
Adds user to a role.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Security_SecurityHub_DeleteSecurityGroup">DeleteSecurityGroup</a></td><td>
Deletes security group.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Security_SecurityHub_DeleteUserAccount">DeleteUserAccount</a></td><td>
Deletes user account.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/jj890470" target="_blank">Dispose()</a></td><td> (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/jj890869" target="_blank">Hub</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Web_Hubs_RecordOperationsHub_1_Dispose">Dispose(Boolean)</a></td><td>
Releases the unmanaged resources used by the <a href="T_GSF_Web_Hubs_RecordOperationsHub_1">RecordOperationsHub(T)</a> object and optionally releases the managed resources.
 (Inherited from <a href="T_GSF_Web_Hubs_RecordOperationsHub_1">RecordOperationsHub(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Hubs_RecordOperationsHub_1_GetConnectionID">GetConnectionID</a></td><td>
Gets connection ID for active hub context, if any.
 (Inherited from <a href="T_GSF_Web_Hubs_RecordOperationsHub_1">RecordOperationsHub(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Security_SecurityHub_GetDefaultNodeID">GetDefaultNodeID</a></td><td>
Gets the default NodeID based on the current configuration.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Security_SecurityHub_GroupIsInRole">GroupIsInRole</a></td><td>
Determines if group is in role based on database ID values.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Security_SecurityHub_GroupNameToSID">GroupNameToSID</a></td><td>
Gets SID for a given group name.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Security_SecurityHub_IsGroupSID">IsGroupSID</a></td><td>
Determines if SID is for a group.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Security_SecurityHub_IsUserSID">IsUserSID</a></td><td>
Determines if SID is for a user.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Web_Hubs_RecordOperationsHub_1_LogException">LogException</a></td><td>
Logs an exception to hub client and any provided log exception delegate.
 (Inherited from <a href="T_GSF_Web_Hubs_RecordOperationsHub_1">RecordOperationsHub(T)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Web_Hubs_RecordOperationsHub_1_LogStatusMessage">LogStatusMessage</a></td><td>
Logs a status message to hub client and any provided log status message delegate.
 (Inherited from <a href="T_GSF_Web_Hubs_RecordOperationsHub_1">RecordOperationsHub(T)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Security_SecurityHub_NewSecurityGroup">NewSecurityGroup</a></td><td>
Creates a new security group model instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Security_SecurityHub_NewUserAccount">NewUserAccount</a></td><td>
Creates a new user account model instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Hubs_RecordOperationsHub_1_OnConnected">OnConnected</a></td><td>
Called when the connection connects to this hub instance.
 (Inherited from <a href="T_GSF_Web_Hubs_RecordOperationsHub_1">RecordOperationsHub(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Hubs_RecordOperationsHub_1_OnDisconnected">OnDisconnected</a></td><td>
Called when a connection disconnects from this hub gracefully or due to a timeout.
 (Inherited from <a href="T_GSF_Web_Hubs_RecordOperationsHub_1">RecordOperationsHub(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/jj890493" target="_blank">OnReconnected</a></td><td>
Called when the connection reconnects to this hub instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/jj890869" target="_blank">Hub</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Security_SecurityHub_QueryApplicationRoles">QueryApplicationRoles</a></td><td>
Gets the current application role records.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Security_SecurityHub_QuerySecurityGroup">QuerySecurityGroup</a></td><td>
Finds the specified security group record.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Security_SecurityHub_QuerySecurityGroupByName">QuerySecurityGroupByName</a></td><td>
Finds the specified security group record by SID or database account name.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Security_SecurityHub_QuerySecurityGroupCount">QuerySecurityGroupCount</a></td><td>
Queries count of security groups.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Security_SecurityHub_QuerySecurityGroups">QuerySecurityGroups</a></td><td>
Queries page of security groups.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Security_SecurityHub_QueryUserAccount">QueryUserAccount</a></td><td>
Finds the specified user account record.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Security_SecurityHub_QueryUserAccountByName">QueryUserAccountByName</a></td><td>
Finds the specified user account record by SID or database account name.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Security_SecurityHub_QueryUserAccountCount">QueryUserAccountCount</a></td><td>
Queries count of user accounts.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Security_SecurityHub_QueryUserAccounts">QueryUserAccounts</a></td><td>
Queries page of user accounts.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Security_SecurityHub_RemoveGroupFromRole">RemoveGroupFromRole</a></td><td>
Removes group from a role.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Security_SecurityHub_RemoveUserFromRole">RemoveUserFromRole</a></td><td>
Removes user from a role.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Security_SecurityHub_SearchSecurityGroups">SearchSecurityGroups</a></td><td>
Searches security groups by resolved names.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Security_SecurityHub_SearchUserAccounts">SearchUserAccounts(String)</a></td><td>
Searches user accounts by resolved names with no limit on total returned records.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Security_SecurityHub_SearchUserAccounts_1">SearchUserAccounts(String, Int32)</a></td><td>
Searches user accounts by resolved names limited to the specified number of records.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Security_SecurityHub_SIDToAccountName">SIDToAccountName</a></td><td>
Gets account name for a given SID.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Security_SecurityHub_UpdateSecurityGroup">UpdateSecurityGroup</a></td><td>
Updates security group.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Security_SecurityHub_UpdateUserAccount">UpdateUserAccount</a></td><td>
Updates user account.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Security_SecurityHub_UserIsInRole">UserIsInRole</a></td><td>
Determines if user is in role based on database ID values.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Security_SecurityHub_UserNameToSID">UserNameToSID</a></td><td>
Gets SID for a given user name.</td></tr></table>&nbsp;
<a href="#securityhub-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Web_Security_SecurityHub_DefaultNodeID">DefaultNodeID</a></td><td>
Gets current default Node ID for security.</td></tr></table>&nbsp;
<a href="#securityhub-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#securityhub-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_Web_Security">GSF.Web.Security Namespace</a><br />