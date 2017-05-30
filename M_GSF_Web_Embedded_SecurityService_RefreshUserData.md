# SecurityService.RefreshUserData Method 
 

Refreshes and returns information about the current user.

**Namespace:**&nbsp;<a href="N_GSF_Web_Embedded">GSF.Web.Embedded</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="T_GSF_Security_UserData">UserData</a> RefreshUserData()
```

**VB**<br />
``` VB
Public Function RefreshUserData As <a href="T_GSF_Security_UserData">UserData</a>
```

**C++**<br />
``` C++
public:
virtual <a href="T_GSF_Security_UserData">UserData</a>^ RefreshUserData() sealed
```

**F#**<br />
``` F#
abstract RefreshUserData : unit -> <a href="T_GSF_Security_UserData">UserData</a> 
override RefreshUserData : unit -> <a href="T_GSF_Security_UserData">UserData</a> 
```

**JavaScript**<br />
``` JavaScript
function RefreshUserData();
```


#### Return Value
Type: <a href="T_GSF_Security_UserData">UserData</a><br />An <a href="T_GSF_Security_UserData">UserData</a> object of the user if user's security context has been initialized, otherwise null.

#### Implements
<a href="M_GSF_Web_Embedded_ISecurityService_RefreshUserData">ISecurityService.RefreshUserData()</a><br />

## See Also


#### Reference
<a href="T_GSF_Web_Embedded_SecurityService">SecurityService Class</a><br /><a href="N_GSF_Web_Embedded">GSF.Web.Embedded Namespace</a><br />