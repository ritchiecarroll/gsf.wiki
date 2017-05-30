# SecurityService.ResetPassword Method 
 

Resets user password.

**Namespace:**&nbsp;<a href="N_GSF_Web_Embedded">GSF.Web.Embedded</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> ResetPassword(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> securityAnswer
)
```

**VB**<br />
``` VB
Public Function ResetPassword ( 
	securityAnswer As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
virtual <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> ResetPassword(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ securityAnswer
) sealed
```

**F#**<br />
``` F#
abstract ResetPassword : 
        securityAnswer : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
override ResetPassword : 
        securityAnswer : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
```

**JavaScript**<br />
``` JavaScript
function ResetPassword(securityAnswer);
```


#### Parameters
&nbsp;<dl><dt>securityAnswer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Answer to user's security question.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if password is reset, otherwise false.

#### Implements
<a href="M_GSF_Web_Embedded_ISecurityService_ResetPassword">ISecurityService.ResetPassword(String)</a><br />

## See Also


#### Reference
<a href="T_GSF_Web_Embedded_SecurityService">SecurityService Class</a><br /><a href="N_GSF_Web_Embedded">GSF.Web.Embedded Namespace</a><br />