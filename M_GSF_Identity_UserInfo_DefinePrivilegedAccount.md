# UserInfo.DefinePrivilegedAccount Method 
 

Defines the credentials of a privileged domain account that can be used for impersonation prior to the retrieval of user information from the Active Directory.

**Namespace:**&nbsp;<a href="N_GSF_Identity">GSF.Identity</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void DefinePrivilegedAccount(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> domain,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> username,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> password
)
```

**VB**<br />
``` VB
Public Sub DefinePrivilegedAccount ( 
	domain As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	username As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	password As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
)
```

**C++**<br />
``` C++
public:
void DefinePrivilegedAccount(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ domain, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ username, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ password
)
```

**F#**<br />
``` F#
member DefinePrivilegedAccount : 
        domain : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        username : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        password : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
function DefinePrivilegedAccount(domain, username, password);
```


#### Parameters
&nbsp;<dl><dt>domain</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Domain of privileged domain user account.</dd><dt>username</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Username of privileged domain user account.</dd><dt>password</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Password of privileged domain user account.</dd></dl>

## Examples
This example shows how to define the identity of the user to be used for retrieving information from Active Directory: 
```
using System;
using GSF.Identity;

class Program
{
    static void Main(string[] args)
    {
        using (UserInfo user = new UserInfo("XYZCorp\\johndoe"))
        {
            // Define the identity to use for retrieving Active Directory information.
            // Persist identity credentials encrypted to the config for easy access.
            user.PersistSettings = true;
            user.DefinePrivilegedAccount("XYZCorp", "admin", "Passw0rd");

            // Retrieve and display user information from Active Directory.
            Console.WriteLine(string.Format("First Name: {0}", user.FirstName));
            Console.WriteLine(string.Format("Last Name: {0}", user.LastName));
            Console.WriteLine(string.Format("Middle Initial: {0}", user.MiddleInitial));
            Console.WriteLine(string.Format("Email Address: {0}", user.Email));
            Console.WriteLine(string.Format("Telephone Number: {0}", user.Telephone));
        }

        Console.ReadLine();
    }
}
```


## See Also


#### Reference
<a href="T_GSF_Identity_UserInfo">UserInfo Class</a><br /><a href="N_GSF_Identity">GSF.Identity Namespace</a><br />