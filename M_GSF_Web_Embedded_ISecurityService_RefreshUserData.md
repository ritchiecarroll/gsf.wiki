# ISecurityService.RefreshUserData Method 
 

Refreshes and returns information about the current user.

**Namespace:**&nbsp;<a href="N_GSF_Web_Embedded">GSF.Web.Embedded</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/ms576472" target="_blank">OperationContractAttribute</a>]
[<a href="http://msdn2.microsoft.com/en-us/library/bb536021" target="_blank">WebGetAttribute</a>(UriTemplate = "/refreshuserdata")]
<a href="T_GSF_Security_UserData">UserData</a> RefreshUserData()
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/ms576472" target="_blank">OperationContractAttribute</a>>
<<a href="http://msdn2.microsoft.com/en-us/library/bb536021" target="_blank">WebGetAttribute</a>(UriTemplate := "/refreshuserdata")>
Function RefreshUserData As <a href="T_GSF_Security_UserData">UserData</a>
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/ms576472" target="_blank">OperationContractAttribute</a>]
[<a href="http://msdn2.microsoft.com/en-us/library/bb536021" target="_blank">WebGetAttribute</a>(UriTemplate = L"/refreshuserdata")]
<a href="T_GSF_Security_UserData">UserData</a>^ RefreshUserData()
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/ms576472" target="_blank">OperationContractAttribute</a>>]
[<<a href="http://msdn2.microsoft.com/en-us/library/bb536021" target="_blank">WebGetAttribute</a>(UriTemplate = "/refreshuserdata")>]
abstract RefreshUserData : unit -> <a href="T_GSF_Security_UserData">UserData</a> 

```

**JavaScript**<br />
``` JavaScript
function RefreshUserData();
```


#### Return Value
Type: <a href="T_GSF_Security_UserData">UserData</a><br />An <a href="T_GSF_Security_UserData">UserData</a> object of the user if user's security context has been initialized, otherwise null.

## See Also


#### Reference
<a href="T_GSF_Web_Embedded_ISecurityService">ISecurityService Interface</a><br /><a href="N_GSF_Web_Embedded">GSF.Web.Embedded Namespace</a><br />