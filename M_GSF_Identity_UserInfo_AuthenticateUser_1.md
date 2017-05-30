# UserInfo.AuthenticateUser Method (String, String, String, String)
 

Authenticates the specified user credentials.

**Namespace:**&nbsp;<a href="N_GSF_Identity">GSF.Identity</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/f8kt7fb8" target="_blank">IPrincipal</a> AuthenticateUser(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> domain,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> userName,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> password,
	out <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> errorMessage
)
```

**VB**<br />
``` VB
Public Shared Function AuthenticateUser ( 
	domain As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	userName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	password As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	<<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>> ByRef errorMessage As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/f8kt7fb8" target="_blank">IPrincipal</a>
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/f8kt7fb8" target="_blank">IPrincipal</a>^ AuthenticateUser(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ domain, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ userName, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ password, 
	[<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>] <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^% errorMessage
)
```

**F#**<br />
``` F#
static member AuthenticateUser : 
        domain : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        userName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        password : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        errorMessage : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> byref -> <a href="http://msdn2.microsoft.com/en-us/library/f8kt7fb8" target="_blank">IPrincipal</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Identity.UserInfo.AuthenticateUser = function(domain, userName, password, errorMessage);
```


#### Parameters
&nbsp;<dl><dt>domain</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Domain of user to authenticate.</dd><dt>userName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Username of user to authenticate.</dd><dt>password</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Password of user to authenticate.</dd><dt>errorMessage</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Error message returned, if authentication fails.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/f8kt7fb8" target="_blank">IPrincipal</a><br />true if the user credentials are authenticated successfully; otherwise false.

## Examples
This example shows how to validate a user's credentials and retrieve an error message if validation fails: 
```
using System;
using GSF.Identity;

class Program
{
    static void Main(string[] args)
    {
        string domain = "XYZCorp";
        string username = "johndoe";
        string password = "password";
        string errorMessage;

        // Authenticate user credentials.
        if ((object)UserInfo.AuthenticateUser(domain, username, password, out errorMessage) != null)
            Console.WriteLine("Successfully authenticated user \"{0}\\{1}\".", domain, username);
        else
            Console.WriteLine("Failed to authenticate user \"{0}\\{1}\" due to exception: {2}", domain, username, errorMessage);

        Console.ReadLine();
    }
}
```


## See Also


#### Reference
<a href="T_GSF_Identity_UserInfo">UserInfo Class</a><br /><a href="Overload_GSF_Identity_UserInfo_AuthenticateUser">AuthenticateUser Overload</a><br /><a href="N_GSF_Identity">GSF.Identity Namespace</a><br />