# SecurityProviderBase.ResetPassword Method 
 

When overridden in a derived class, resets user password in the backend datastore.

**Namespace:**&nbsp;<a href="N_GSF_Security">GSF.Security</a><br />**Assembly:**&nbsp;GSF.Security (in GSF.Security.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public abstract <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> ResetPassword(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> securityAnswer
)
```

**VB**<br />
``` VB
Public MustOverride Function ResetPassword ( 
	securityAnswer As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
virtual <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> ResetPassword(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ securityAnswer
) abstract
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

#### Implements
<a href="M_GSF_Security_ISecurityProvider_ResetPassword">ISecurityProvider.ResetPassword(String)</a><br />

## See Also


#### Reference
<a href="T_GSF_Security_SecurityProviderBase">SecurityProviderBase Class</a><br /><a href="N_GSF_Security">GSF.Security Namespace</a><br />