# UserInfo.EndImpersonation Method 
 

Ends the impersonation of the specified user.

**Namespace:**&nbsp;<a href="N_GSF_Identity">GSF.Identity</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static void EndImpersonation(
	<a href="http://msdn2.microsoft.com/en-us/library/5z4b2h41" target="_blank">WindowsImpersonationContext</a> impersonatedUser
)
```

**VB**<br />
``` VB
Public Shared Sub EndImpersonation ( 
	impersonatedUser As <a href="http://msdn2.microsoft.com/en-us/library/5z4b2h41" target="_blank">WindowsImpersonationContext</a>
)
```

**C++**<br />
``` C++
public:
static void EndImpersonation(
	<a href="http://msdn2.microsoft.com/en-us/library/5z4b2h41" target="_blank">WindowsImpersonationContext</a>^ impersonatedUser
)
```

**F#**<br />
``` F#
static member EndImpersonation : 
        impersonatedUser : <a href="http://msdn2.microsoft.com/en-us/library/5z4b2h41" target="_blank">WindowsImpersonationContext</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
GSF.Identity.UserInfo.EndImpersonation = function(impersonatedUser);
```


#### Parameters
&nbsp;<dl><dt>impersonatedUser</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/5z4b2h41" target="_blank">System.Security.Principal.WindowsImpersonationContext</a><br /><a href="http://msdn2.microsoft.com/en-us/library/5z4b2h41" target="_blank">WindowsImpersonationContext</a> of the impersonated user.</dd></dl>

## Examples
This example shows how to terminate an active user impersonation: 
```
using System;
using System.IO;
using System.Security.Principal;
using GSF.Identity;

class Program
{
    static void Main(string[] args)
    {
        // Impersonate user.
        WindowsImpersonationContext context = UserInfo.ImpersonateUser("XYZCorp", "johndoe", "password");
        // Perform operation requiring elevated privileges.
        Console.WriteLine(File.ReadAllText(@"\\server\share\file.xml"));
        // End the impersonation.
        UserInfo.EndImpersonation(context);

        Console.ReadLine();
    }
}
```


## See Also


#### Reference
<a href="T_GSF_Identity_UserInfo">UserInfo Class</a><br /><a href="N_GSF_Identity">GSF.Identity Namespace</a><br />