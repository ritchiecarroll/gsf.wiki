# SecurityService.Authenticate Method 
 

Authenticates a user and caches the security context upon successful authentication for subsequent use.

**Namespace:**&nbsp;<a href="N_GSF_Web_Embedded">GSF.Web.Embedded</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="T_GSF_Security_UserData">UserData</a> Authenticate(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> username,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> password
)
```

**VB**<br />
``` VB
Public Function Authenticate ( 
	username As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	password As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
) As <a href="T_GSF_Security_UserData">UserData</a>
```

**C++**<br />
``` C++
public:
virtual <a href="T_GSF_Security_UserData">UserData</a>^ Authenticate(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ username, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ password
) sealed
```

**F#**<br />
``` F#
abstract Authenticate : 
        username : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        password : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> <a href="T_GSF_Security_UserData">UserData</a> 
override Authenticate : 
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

#### Implements
<a href="M_GSF_Web_Embedded_ISecurityService_Authenticate">ISecurityService.Authenticate(String, String)</a><br />

## See Also


#### Reference
<a href="T_GSF_Web_Embedded_SecurityService">SecurityService Class</a><br /><a href="N_GSF_Web_Embedded">GSF.Web.Embedded Namespace</a><br />