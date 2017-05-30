# UserInfo.ImpersonateUser Method 
 

Impersonates the specified user.

**Namespace:**&nbsp;<a href="N_GSF_Identity">GSF.Identity</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/5z4b2h41" target="_blank">WindowsImpersonationContext</a> ImpersonateUser(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> domain,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> userName,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> password
)
```

**VB**<br />
``` VB
Public Shared Function ImpersonateUser ( 
	domain As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	userName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	password As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/5z4b2h41" target="_blank">WindowsImpersonationContext</a>
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/5z4b2h41" target="_blank">WindowsImpersonationContext</a>^ ImpersonateUser(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ domain, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ userName, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ password
)
```

**F#**<br />
``` F#
static member ImpersonateUser : 
        domain : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        userName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        password : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> <a href="http://msdn2.microsoft.com/en-us/library/5z4b2h41" target="_blank">WindowsImpersonationContext</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Identity.UserInfo.ImpersonateUser = function(domain, userName, password);
```


#### Parameters
&nbsp;<dl><dt>domain</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Domain of user to impersonate.</dd><dt>userName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Username of user to impersonate.</dd><dt>password</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Password of user to impersonate.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/5z4b2h41" target="_blank">WindowsImpersonationContext</a><br />A <a href="http://msdn2.microsoft.com/en-us/library/5z4b2h41" target="_blank">WindowsImpersonationContext</a> object of the impersonated user.

## Remarks
After impersonating a user the code executes under the impersonated user's identity.

## Examples
This example shows how to impersonate a user: 
```
using System;
using GSF.Identity;

class Program
{
    static void Main(string[] args)
    {
        Console.WriteLine(string.Format("User before impersonation: {0}", UserInfo.CurrentUserID));
        UserInfo.ImpersonateUser("XYZCorp", "johndoe", "password"); // Impersonate user.
        Console.WriteLine(string.Format("User after impersonation: {0}", UserInfo.CurrentUserID));

        Console.ReadLine();
    }
}
```


## See Also


#### Reference
<a href="T_GSF_Identity_UserInfo">UserInfo Class</a><br /><a href="N_GSF_Identity">GSF.Identity Namespace</a><br />