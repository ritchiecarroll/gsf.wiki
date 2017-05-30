# ISecurityService.Authenticate Method 
 

Authenticates a user and caches the security context upon successful authentication for subsequent use.

**Namespace:**&nbsp;<a href="N_GSF_Web_Embedded">GSF.Web.Embedded</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/ms576472" target="_blank">OperationContractAttribute</a>]
[<a href="http://msdn2.microsoft.com/en-us/library/bb536021" target="_blank">WebGetAttribute</a>(UriTemplate = "/authenticate?username={username}&password={password}")]
<a href="T_GSF_Security_UserData">UserData</a> Authenticate(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> username,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> password
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/ms576472" target="_blank">OperationContractAttribute</a>>
<<a href="http://msdn2.microsoft.com/en-us/library/bb536021" target="_blank">WebGetAttribute</a>(UriTemplate := "/authenticate?username={username}&password={password}")>
Function Authenticate ( 
	username As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	password As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
) As <a href="T_GSF_Security_UserData">UserData</a>
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/ms576472" target="_blank">OperationContractAttribute</a>]
[<a href="http://msdn2.microsoft.com/en-us/library/bb536021" target="_blank">WebGetAttribute</a>(UriTemplate = L"/authenticate?username={username}&password={password}")]
<a href="T_GSF_Security_UserData">UserData</a>^ Authenticate(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ username, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ password
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/ms576472" target="_blank">OperationContractAttribute</a>>]
[<<a href="http://msdn2.microsoft.com/en-us/library/bb536021" target="_blank">WebGetAttribute</a>(UriTemplate = "/authenticate?username={username}&password={password}")>]
abstract Authenticate : 
        username : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        password : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> <a href="T_GSF_Security_UserData">UserData</a> 

```

**JavaScript**<br />
``` JavaScript
function Authenticate(username, password);
```


#### Parameters
&nbsp;<dl><dt>username</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Username of the user.</dd><dt>password</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Password of the user.</dd></dl>

#### Return Value
Type: <a href="T_GSF_Security_UserData">UserData</a><br />An <a href="T_GSF_Security_UserData">UserData</a> object of the user.

## See Also


#### Reference
<a href="T_GSF_Web_Embedded_ISecurityService">ISecurityService Interface</a><br /><a href="N_GSF_Web_Embedded">GSF.Web.Embedded Namespace</a><br />