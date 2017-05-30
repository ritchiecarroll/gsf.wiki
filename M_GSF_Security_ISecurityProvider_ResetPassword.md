# ISecurityProvider.ResetPassword Method 
 

Resets user password in the backend data store.

**Namespace:**&nbsp;<a href="N_GSF_Security">GSF.Security</a><br />**Assembly:**&nbsp;GSF.Security (in GSF.Security.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> ResetPassword(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> securityAnswer
)
```

**VB**<br />
``` VB
Function ResetPassword ( 
	securityAnswer As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> ResetPassword(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ securityAnswer
)
```

**F#**<br />
``` F#
abstract ResetPassword : 
        securityAnswer : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 

```

**JavaScript**<br />
``` JavaScript
function ResetPassword(securityAnswer);
```


#### Parameters
&nbsp;<dl><dt>securityAnswer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Answer to the user's security question.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the password is reset, otherwise false.

## See Also


#### Reference
<a href="T_GSF_Security_ISecurityProvider">ISecurityProvider Interface</a><br /><a href="N_GSF_Security">GSF.Security Namespace</a><br />