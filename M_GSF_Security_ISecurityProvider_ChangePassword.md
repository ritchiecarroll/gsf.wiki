# ISecurityProvider.ChangePassword Method 
 

Changes user password in the backend data store.

**Namespace:**&nbsp;<a href="N_GSF_Security">GSF.Security</a><br />**Assembly:**&nbsp;GSF.Security (in GSF.Security.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> ChangePassword(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> oldPassword,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> newPassword
)
```

**VB**<br />
``` VB
Function ChangePassword ( 
	oldPassword As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	newPassword As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> ChangePassword(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ oldPassword, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ newPassword
)
```

**F#**<br />
``` F#
abstract ChangePassword : 
        oldPassword : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        newPassword : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 

```

**JavaScript**<br />
``` JavaScript
function ChangePassword(oldPassword, newPassword);
```


#### Parameters
&nbsp;<dl><dt>oldPassword</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />User's current password.</dd><dt>newPassword</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />User's new password.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the password is changed, otherwise false.

## See Also


#### Reference
<a href="T_GSF_Security_ISecurityProvider">ISecurityProvider Interface</a><br /><a href="N_GSF_Security">GSF.Security Namespace</a><br />