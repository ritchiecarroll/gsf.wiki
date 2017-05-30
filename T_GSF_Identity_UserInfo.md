# UserInfo Class
 

Represents information about a local user or a domain user (e.g., from Active Directory).


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.Identity.UserInfo<br />
**Namespace:**&nbsp;<a href="N_GSF_Identity">GSF.Identity</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public sealed class UserInfo : <a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>, 
	<a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>, <a href="T_GSF_Configuration_IPersistSettings">IPersistSettings</a>
```

**VB**<br />
``` VB
Public NotInheritable Class UserInfo
	Implements <a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>, <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>, <a href="T_GSF_Configuration_IPersistSettings">IPersistSettings</a>
```

**C++**<br />
``` C++
public ref class UserInfo sealed : <a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>, 
	<a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>, <a href="T_GSF_Configuration_IPersistSettings">IPersistSettings</a>
```

**F#**<br />
``` F#
[<SealedAttribute>]
type UserInfo =  
    class
        interface <a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>
        interface <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
        interface <a href="T_GSF_Configuration_IPersistSettings">IPersistSettings</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.Identity.UserInfo = function();

Type.createClass(
	'GSF.Identity.UserInfo',
	null,
	<a href="T_GSF_ISupportLifecycle">GSF.ISupportLifecycle</a>,
	<a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>,
	<a href="T_GSF_Configuration_IPersistSettings">GSF.Configuration.IPersistSettings</a>);
```

The UserInfo type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Identity_UserInfo__ctor">UserInfo(String)</a></td><td>
Initializes a new instance of the UserInfo class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Identity_UserInfo__ctor_1">UserInfo(String, String)</a></td><td>
Initializes a new instance of the UserInfo class.</td></tr></table>&nbsp;
<a href="#userinfo-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Identity_UserInfo_AccountCreationDate">AccountCreationDate</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> when the account was created.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Identity_UserInfo_AccountIsDisabled">AccountIsDisabled</a></td><td>
Gets flag that determines if account is disabled for this user.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Identity_UserInfo_AccountIsLockedOut">AccountIsLockedOut</a></td><td>
Gets flag that determines if account is locked-out for this user.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Identity_UserInfo_City">City</a></td><td>
Gets the City where the user works.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Identity_UserInfo_Company">Company</a></td><td>
Gets the Company of the user.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_GSF_Identity_UserInfo_CurrentUserID">CurrentUserID</a></td><td>
Gets the ID name of the current user.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_GSF_Identity_UserInfo_CurrentUserInfo">CurrentUserInfo</a></td><td>
Gets the UserInfo object for the <a href="P_GSF_Identity_UserInfo_CurrentUserID">CurrentUserID</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Identity_UserInfo_Department">Department</a></td><td>
Gets the Department where the user works.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Identity_UserInfo_Description">Description</a></td><td>
Gets the description specified for the user.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Identity_UserInfo_DisplayName">DisplayName</a></td><td>
Gets the Display Name the user.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Identity_UserInfo_Domain">Domain</a></td><td>
Gets the domain for the user.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Identity_UserInfo_DomainRespondsForUser">DomainRespondsForUser</a></td><td>
Gets flag that determines if domain is responding to user existence.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Identity_UserInfo_Email">Email</a></td><td>
Gets the E-Mail address of the user.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Identity_UserInfo_Exists">Exists</a></td><td>
Gets flag that determines if user exists.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Identity_UserInfo_FirstName">FirstName</a></td><td>
Gets the First Name of the user.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Identity_UserInfo_FullName">FullName</a></td><td>
Gets the Full Name of the user.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Identity_UserInfo_Groups">Groups</a></td><td>
Gets all the groups associated with the user - this includes local groups and Active Directory groups if applicable.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Identity_UserInfo_IsLocalAccount">IsLocalAccount</a></td><td>
Gets flag that determines if this UserInfo instance is based on a local account instead of found through LDAP.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Identity_UserInfo_LastLogon">LastLogon</a></td><td>
Gets the last login time of the user.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Identity_UserInfo_LastName">LastName</a></td><td>
Gets the Last Name of the user.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Identity_UserInfo_LdapID">LdapID</a></td><td>
Gets the ID of the user in LDAP format.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Identity_UserInfo_LdapPath">LdapPath</a></td><td>
Gets LDAP path defined for this user, if any.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Identity_UserInfo_LocalGroups">LocalGroups</a></td><td>
Gets the local groups the user is a member of.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Identity_UserInfo_LoginID">LoginID</a></td><td>
Gets the Login ID of the user.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_GSF_Identity_UserInfo_MachineIsJoinedToDomain">MachineIsJoinedToDomain</a></td><td>
Gets a boolean value that indicates whether the current machine is joined to a domain (non-local such as AD or LDAP).</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Identity_UserInfo_Mailbox">Mailbox</a></td><td>
Gets the Mailbox address of where the user works.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Identity_UserInfo_MaximumPasswordAge">MaximumPasswordAge</a></td><td>
Gets this maximum password age for the user.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Identity_UserInfo_MiddleInitial">MiddleInitial</a></td><td>
Gets the Middle Initial of the user.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Identity_UserInfo_NextPasswordChangeDate">NextPasswordChangeDate</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a>, in UTC, of next password change for the user.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Identity_UserInfo_Office">Office</a></td><td>
Gets the Office location of the user.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Identity_UserInfo_PasswordCannotChange">PasswordCannotChange</a></td><td>
Gets flag that determines if account password cannot change for this user.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Identity_UserInfo_PasswordDoesNotExpire">PasswordDoesNotExpire</a></td><td>
Gets flag that determines if account password does not expire for this user.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Identity_UserInfo_PersistSettings">PersistSettings</a></td><td>
Gets or sets a boolean value that indicates whether the settings of UserInfo object are to be saved to the config file.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_GSF_Identity_UserInfo_RemoteUserID">RemoteUserID</a></td><td>
Gets the <a href="P_GSF_Identity_UserInfo_LoginID">LoginID</a> of the remote web user.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_GSF_Identity_UserInfo_RemoteUserInfo">RemoteUserInfo</a></td><td>
Gets the UserInfo object for the <a href="P_GSF_Identity_UserInfo_RemoteUserID">RemoteUserID</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Identity_UserInfo_SettingsCategory">SettingsCategory</a></td><td>
Gets or sets the category under which the settings of UserInfo object are to be saved to the config file if the <a href="P_GSF_Identity_UserInfo_PersistSettings">PersistSettings</a> property is set to true.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Identity_UserInfo_Telephone">Telephone</a></td><td>
Gets the Telephone Number of the user.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Identity_UserInfo_Title">Title</a></td><td>
Gets the Title of the user.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Identity_UserInfo_UserAccountControl">UserAccountControl</a></td><td>
Gets the account control information of the user.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Identity_UserInfo_UserName">UserName</a></td><td>
Gets the user name of the user.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Identity_UserInfo_Webpage">Webpage</a></td><td>
Gets the web page address of the user.</td></tr></table>&nbsp;
<a href="#userinfo-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Identity_UserInfo_AddUserToLocalGroup">AddUserToLocalGroup</a></td><td>
Adds an existing user to the specified local *groupName*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_GSF_Identity_UserInfo_AuthenticateUser">AuthenticateUser(String, String, String)</a></td><td>
Authenticates the specified user credentials.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_GSF_Identity_UserInfo_AuthenticateUser_1">AuthenticateUser(String, String, String, String)</a></td><td>
Authenticates the specified user credentials.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Identity_UserInfo_ChangePassword">ChangePassword</a></td><td>
Attempts to change the user's password.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Identity_UserInfo_CreateLocalGroup">CreateLocalGroup</a></td><td>
Creates a new local group if it does not exist already.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Identity_UserInfo_CreateLocalUser">CreateLocalUser</a></td><td>
Creates a new local user if it does not exist already.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_GSF_Identity_UserInfo_DefinePrivilegedAccount">DefinePrivilegedAccount</a></td><td>
Defines the credentials of a privileged domain account that can be used for impersonation prior to the retrieval of user information from the Active Directory.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Identity_UserInfo_Dispose">Dispose</a></td><td>
Releases all the resources used by the UserInfo object.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_GSF_Identity_UserInfo_EndImpersonation">EndImpersonation</a></td><td>
Ends the impersonation of the specified user.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Identity_UserInfo_Finalize">Finalize</a></td><td>
Releases the unmanaged resources before the UserInfo object is reclaimed by <a href="http://msdn2.microsoft.com/en-us/library/a0fwz4wc" target="_blank">GC</a>.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Object.Finalize()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Identity_UserInfo_GetBuiltInLocalGroups">GetBuiltInLocalGroups</a></td><td>
Returns a sorted list of the common built-in local groups. On Windows these groups have a domain name of BUILTIN.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Identity_UserInfo_GetLocalGroupUserList">GetLocalGroupUserList</a></td><td>
Gets a list of users that exist in the specified local *groupName*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Identity_UserInfo_GetUserPropertyValue">GetUserPropertyValue</a></td><td>
Returns the value for specified active directory property.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Identity_UserInfo_GroupNameToSID">GroupNameToSID</a></td><td>
Converts the given group name to the SID corresponding to that name.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Identity_UserInfo_ImpersonatePrivilegedAccount">ImpersonatePrivilegedAccount</a></td><td>
Impersonates the defined privileged domain account.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_GSF_Identity_UserInfo_ImpersonateUser">ImpersonateUser</a></td><td>
Impersonates the specified user.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Identity_UserInfo_Initialize">Initialize</a></td><td>
Initializes the UserInfo object.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Identity_UserInfo_IsGroupSID">IsGroupSID</a></td><td>
Determines whether the given security identifier identifies a group.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Identity_UserInfo_IsLocalDomain">IsLocalDomain</a></td><td>
Determines if specified *domain* is the local domain (i.e., local machine).</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Identity_UserInfo_IsUserSID">IsUserSID</a></td><td>
Determines whether the given security identifier identifies a user account.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Identity_UserInfo_LoadSettings">LoadSettings</a></td><td>
Loads saved settings for the UserInfo object from the config file if the <a href="P_GSF_Identity_UserInfo_PersistSettings">PersistSettings</a> property is set to true.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Identity_UserInfo_LocalGroupExists">LocalGroupExists</a></td><td>
Determines if local group exists.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Identity_UserInfo_LocalUserExists">LocalUserExists</a></td><td>
Determines if local user exists.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Identity_UserInfo_RemoveLocalGroup">RemoveLocalGroup</a></td><td>
Removes local group if it exists.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Identity_UserInfo_RemoveLocalUser">RemoveLocalUser</a></td><td>
Removes local user if it exists.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Identity_UserInfo_RemoveUserFromLocalGroup">RemoveUserFromLocalGroup</a></td><td>
Removes an existing user from the specified local *groupName*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Identity_UserInfo_SaveSettings">SaveSettings</a></td><td>
Saves settings for the UserInfo object to the config file if the <a href="P_GSF_Identity_UserInfo_PersistSettings">PersistSettings</a> property is set to true.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Identity_UserInfo_SetLocalUserPassword">SetLocalUserPassword</a></td><td>
Sets local user's password.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Identity_UserInfo_SIDToAccountName">SIDToAccountName</a></td><td>
Converts the given SID to the corresponding account name.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Identity_UserInfo_UserIsInLocalGroup">UserIsInLocalGroup</a></td><td>
Determines if user is in the specified local *groupName*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Identity_UserInfo_UserNameToSID">UserNameToSID</a></td><td>
Converts the given user name to the SID corresponding to that name.</td></tr></table>&nbsp;
<a href="#userinfo-class">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Identity_UserInfo_Disposed">Disposed</a></td><td>
Occurs when the class has been disposed.</td></tr></table>&nbsp;
<a href="#userinfo-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Identity_UserInfo_DefaultPersistSettings">DefaultPersistSettings</a></td><td>
Specifies the default value for the <a href="P_GSF_Identity_UserInfo_PersistSettings">PersistSettings</a> property.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Identity_UserInfo_DefaultSettingsCategory">DefaultSettingsCategory</a></td><td>
Specifies the default value for the <a href="P_GSF_Identity_UserInfo_SettingsCategory">SettingsCategory</a> property.</td></tr></table>&nbsp;
<a href="#userinfo-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#userinfo-class">Back to Top</a>

## Remarks
See <a href="http://msdn.microsoft.com/en-us/library/ms677980.aspx" target="_blank">http://msdn.microsoft.com/en-us/library/ms677980.aspx</a> for more information on active directory properties.

## Examples
This example shows how to retrieve user information from Active Directory: 
```
using System;
using GSF.Identity;

class Program
{
    static void Main(string[] args)
    {
        // Retrieve and display user information from Active Directory.
        using (UserInfo user = new UserInfo("XYZCorp\\johndoe"))
        {
            Console.WriteLine(string.Format("First Name: {0}", user.FirstName));
            Console.WriteLine(string.Format("Last Name: {0}", user.LastName));
            Console.WriteLine(string.Format("Middle Initial: {0}", user.MiddleInitial));
            Console.WriteLine(string.Format("Email Address: {0}", user.Email));
            Console.WriteLine(string.Format("Telephone Number: {0}", user.Telephone));
        }

        Console.ReadLine();
    }
}
```
 This example shows the config file section that can be used to specify the domain account to be used for Active Directory queries: 
```
<?xml version="1.0"?>
<configuration>
  <configSections>
    <section name="categorizedSettings" type="GSF.Configuration.CategorizedSettingsSection, GSF.Core" />
  </configSections>
  <categorizedSettings>
    <activeDirectory>
      <add name="PrivilegedDomain" value="" description="Domain of privileged domain user account."
        encrypted="false" />
      <add name="PrivilegedUserName" value="" description="Username of privileged domain user account."
        encrypted="false" />
      <add name="PrivilegedPassword" value="" description="Password of privileged domain user account."
        encrypted="true" />
    </activeDirectory>
  </categorizedSettings>
</configuration>
```


## See Also


#### Reference
<a href="N_GSF_Identity">GSF.Identity Namespace</a><br />