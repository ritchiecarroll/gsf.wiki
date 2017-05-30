# UserInfo Constructor (String, String)
 

Initializes a new instance of the <a href="T_GSF_Identity_UserInfo">UserInfo</a> class.

**Namespace:**&nbsp;<a href="N_GSF_Identity">GSF.Identity</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public UserInfo(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> loginID,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> ldapPath
)
```

**VB**<br />
``` VB
Public Sub New ( 
	loginID As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	ldapPath As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
)
```

**C++**<br />
``` C++
public:
UserInfo(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ loginID, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ ldapPath
)
```

**F#**<br />
``` F#
new : 
        loginID : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ldapPath : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> UserInfo
```

**JavaScript**<br />
``` JavaScript
GSF.Identity.UserInfo = function(loginID, ldapPath);
```


#### Parameters
&nbsp;<dl><dt>loginID</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Login ID in 'domain\username' format of the user's account whose information is to be retrieved. Login ID can also be specified in 'username' format without the domain name, in which case the domain name will be approximated based on the privileged user domain if specified, default logon domain of the host machine if available, or the domain of the identity that owns the host process.</dd><dt>ldapPath</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />String in 'LDAP://' format that specifies the Active Directory node where search for the user starts.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*loginID* is a null or empty string.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Identity_UserInfo">UserInfo Class</a><br /><a href="Overload_GSF_Identity_UserInfo__ctor">UserInfo Overload</a><br /><a href="N_GSF_Identity">GSF.Identity Namespace</a><br />