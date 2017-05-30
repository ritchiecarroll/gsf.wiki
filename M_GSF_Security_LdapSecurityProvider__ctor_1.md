# LdapSecurityProvider Constructor (String, Boolean, Boolean, Boolean, Boolean)
 

Initializes a new instance of the <a href="T_GSF_Security_LdapSecurityProvider">LdapSecurityProvider</a> class.

**Namespace:**&nbsp;<a href="N_GSF_Security">GSF.Security</a><br />**Assembly:**&nbsp;GSF.Security (in GSF.Security.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected LdapSecurityProvider(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> username,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> canRefreshData,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> canUpdateData,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> canResetPassword,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> canChangePassword
)
```

**VB**<br />
``` VB
Protected Sub New ( 
	username As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	canRefreshData As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>,
	canUpdateData As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>,
	canResetPassword As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>,
	canChangePassword As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
)
```

**C++**<br />
``` C++
protected:
LdapSecurityProvider(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ username, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> canRefreshData, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> canUpdateData, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> canResetPassword, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> canChangePassword
)
```

**F#**<br />
``` F#
new : 
        username : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        canRefreshData : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> * 
        canUpdateData : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> * 
        canResetPassword : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> * 
        canChangePassword : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> -> LdapSecurityProvider
```

**JavaScript**<br />
``` JavaScript
GSF.Security.LdapSecurityProvider = function(username, canRefreshData, canUpdateData, canResetPassword, canChangePassword);
```


#### Parameters
&nbsp;<dl><dt>username</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Name that uniquely identifies the user.</dd><dt>canRefreshData</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />true if the security provider can refresh <a href="T_GSF_Security_UserData">UserData</a> from the backend data store, otherwise false.</dd><dt>canUpdateData</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />true if the security provider can update <a href="T_GSF_Security_UserData">UserData</a> in the backend data store, otherwise false.</dd><dt>canResetPassword</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />true if the security provider can reset user password, otherwise false.</dd><dt>canChangePassword</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />true if the security provider can change user password, otherwise false.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Security_LdapSecurityProvider">LdapSecurityProvider Class</a><br /><a href="Overload_GSF_Security_LdapSecurityProvider__ctor">LdapSecurityProvider Overload</a><br /><a href="N_GSF_Security">GSF.Security Namespace</a><br />