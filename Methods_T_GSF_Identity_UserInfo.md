# UserInfo Methods
 

The <a href="T_GSF_Identity_UserInfo">UserInfo</a> type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Identity_UserInfo_AddUserToLocalGroup">AddUserToLocalGroup</a></td><td>
Adds an existing user to the specified local *groupName*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_GSF_Identity_UserInfo_AuthenticateUser">AuthenticateUser(String, String, String)</a></td><td>
Authenticates the specified user credentials.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_GSF_Identity_UserInfo_AuthenticateUser_1">AuthenticateUser(String, String, String, String)</a></td><td>
Authenticates the specified user credentials.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Identity_UserInfo_ChangePassword">ChangePassword</a></td><td>
Attempts to change the user's password.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Identity_UserInfo_CreateLocalGroup">CreateLocalGroup</a></td><td>
Creates a new local group if it does not exist already.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Identity_UserInfo_CreateLocalUser">CreateLocalUser</a></td><td>
Creates a new local user if it does not exist already.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_GSF_Identity_UserInfo_DefinePrivilegedAccount">DefinePrivilegedAccount</a></td><td>
Defines the credentials of a privileged domain account that can be used for impersonation prior to the retrieval of user information from the Active Directory.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Identity_UserInfo_Dispose">Dispose</a></td><td>
Releases all the resources used by the <a href="T_GSF_Identity_UserInfo">UserInfo</a> object.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")![Code example](media/CodeExample.png "Code example")</td><td><a href="M_GSF_Identity_UserInfo_EndImpersonation">EndImpersonation</a></td><td>
Ends the impersonation of the specified user.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Identity_UserInfo_Finalize">Finalize</a></td><td>
Releases the unmanaged resources before the <a href="T_GSF_Identity_UserInfo">UserInfo</a> object is reclaimed by <a href="http://msdn2.microsoft.com/en-us/library/a0fwz4wc" target="_blank">GC</a>.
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
Initializes the <a href="T_GSF_Identity_UserInfo">UserInfo</a> object.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Identity_UserInfo_IsGroupSID">IsGroupSID</a></td><td>
Determines whether the given security identifier identifies a group.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Identity_UserInfo_IsLocalDomain">IsLocalDomain</a></td><td>
Determines if specified *domain* is the local domain (i.e., local machine).</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Identity_UserInfo_IsUserSID">IsUserSID</a></td><td>
Determines whether the given security identifier identifies a user account.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Identity_UserInfo_LoadSettings">LoadSettings</a></td><td>
Loads saved settings for the <a href="T_GSF_Identity_UserInfo">UserInfo</a> object from the config file if the <a href="P_GSF_Identity_UserInfo_PersistSettings">PersistSettings</a> property is set to true.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Identity_UserInfo_LocalGroupExists">LocalGroupExists</a></td><td>
Determines if local group exists.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Identity_UserInfo_LocalUserExists">LocalUserExists</a></td><td>
Determines if local user exists.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Identity_UserInfo_RemoveLocalGroup">RemoveLocalGroup</a></td><td>
Removes local group if it exists.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Identity_UserInfo_RemoveLocalUser">RemoveLocalUser</a></td><td>
Removes local user if it exists.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Identity_UserInfo_RemoveUserFromLocalGroup">RemoveUserFromLocalGroup</a></td><td>
Removes an existing user from the specified local *groupName*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Identity_UserInfo_SaveSettings">SaveSettings</a></td><td>
Saves settings for the <a href="T_GSF_Identity_UserInfo">UserInfo</a> object to the config file if the <a href="P_GSF_Identity_UserInfo_PersistSettings">PersistSettings</a> property is set to true.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Identity_UserInfo_SetLocalUserPassword">SetLocalUserPassword</a></td><td>
Sets local user's password.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Identity_UserInfo_SIDToAccountName">SIDToAccountName</a></td><td>
Converts the given SID to the corresponding account name.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Identity_UserInfo_UserIsInLocalGroup">UserIsInLocalGroup</a></td><td>
Determines if user is in the specified local *groupName*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Identity_UserInfo_UserNameToSID">UserNameToSID</a></td><td>
Converts the given user name to the SID corresponding to that name.</td></tr></table>&nbsp;
<a href="#userinfo-methods">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#userinfo-methods">Back to Top</a>

## See Also


#### Reference
<a href="T_GSF_Identity_UserInfo">UserInfo Class</a><br /><a href="N_GSF_Identity">GSF.Identity Namespace</a><br />