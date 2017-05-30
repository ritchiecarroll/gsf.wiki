# UserAccountControl Methods
 

The <a href="T_GSF_Identity_UserAccountControl">UserAccountControl</a> type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Identity_UserAccountControl_CreateProcessAsAdmin">CreateProcessAsAdmin</a></td><td>
Creates a process under the elevated token, regardless of UAC settings or the manifest associated with that process.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Identity_UserAccountControl_CreateProcessAsStandardUser">CreateProcessAsStandardUser</a></td><td>
Creates a process under the standard user if the current process is elevated. The identity of the standard user is determined by retrieving the user token of the currently running Explorer (shell) process.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Identity_UserAccountControl_DisableUac">DisableUac</a></td><td>
Disables User Account Control by changing the LUA registry key. The changes do not have effect until the system is restarted.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Identity_UserAccountControl_DisableUacAndRestartWindows">DisableUacAndRestartWindows</a></td><td>
Disables User Account Control and restarts the system.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Identity_UserAccountControl_EnableUac">EnableUac</a></td><td>
Enables User Account Control by changing the LUA registry key. The changes do not have effect until the system is restarted.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Identity_UserAccountControl_EnableUacAndRestartWindows">EnableUacAndRestartWindows</a></td><td>
Enables User Account Control and restarts the system.</td></tr></table>&nbsp;
<a href="#useraccountcontrol-methods">Back to Top</a>

## See Also


#### Reference
<a href="T_GSF_Identity_UserAccountControl">UserAccountControl Class</a><br /><a href="N_GSF_Identity">GSF.Identity Namespace</a><br />