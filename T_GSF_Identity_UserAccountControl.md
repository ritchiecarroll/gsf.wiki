# UserAccountControl Class
 

Provides facilities for enabling and disabling User Account Control (UAC), determining elevation and virtualization status, and launching a process under elevated credentials.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.Identity.UserAccountControl<br />
**Namespace:**&nbsp;<a href="N_GSF_Identity">GSF.Identity</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static class UserAccountControl
```

**VB**<br />
``` VB
Public NotInheritable Class UserAccountControl
```

**C++**<br />
``` C++
public ref class UserAccountControl abstract sealed
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
[<SealedAttribute>]
type UserAccountControl =  class end
```

**JavaScript**<br />
``` JavaScript
GSF.Identity.UserAccountControl = function();

Type.createClass(
	'GSF.Identity.UserAccountControl');
```

The UserAccountControl type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_GSF_Identity_UserAccountControl_IsCurrentProcessElevated">IsCurrentProcessElevated</a></td><td>
Returns `true` if the current process is elevated, i.e. if the process went through an elevation consent phase.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_GSF_Identity_UserAccountControl_IsCurrentProcessVirtualized">IsCurrentProcessVirtualized</a></td><td>
Returns `true` if the current process is using UAC virtualization.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_GSF_Identity_UserAccountControl_IsUacEnabled">IsUacEnabled</a></td><td>
Returns `true` if User Account Control (UAC) is enabled on this machine.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_GSF_Identity_UserAccountControl_IsUserAdmin">IsUserAdmin</a></td><td>
Returns `true` if the current user has administrator privileges.</td></tr></table>&nbsp;
<a href="#useraccountcontrol-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Identity_UserAccountControl_CreateProcessAsAdmin">CreateProcessAsAdmin</a></td><td>
Creates a process under the elevated token, regardless of UAC settings or the manifest associated with that process.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Identity_UserAccountControl_CreateProcessAsStandardUser">CreateProcessAsStandardUser</a></td><td>
Creates a process under the standard user if the current process is elevated. The identity of the standard user is determined by retrieving the user token of the currently running Explorer (shell) process.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Identity_UserAccountControl_DisableUac">DisableUac</a></td><td>
Disables User Account Control by changing the LUA registry key. The changes do not have effect until the system is restarted.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Identity_UserAccountControl_DisableUacAndRestartWindows">DisableUacAndRestartWindows</a></td><td>
Disables User Account Control and restarts the system.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Identity_UserAccountControl_EnableUac">EnableUac</a></td><td>
Enables User Account Control by changing the LUA registry key. The changes do not have effect until the system is restarted.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Identity_UserAccountControl_EnableUacAndRestartWindows">EnableUacAndRestartWindows</a></td><td>
Enables User Account Control and restarts the system.</td></tr></table>&nbsp;
<a href="#useraccountcontrol-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_Identity">GSF.Identity Namespace</a><br />