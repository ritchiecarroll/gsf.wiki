# ISecurityService.ChangePassword Method 
 

Changes user password.

**Namespace:**&nbsp;<a href="N_GSF_Web_Embedded">GSF.Web.Embedded</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/ms576472" target="_blank">OperationContractAttribute</a>]
[<a href="http://msdn2.microsoft.com/en-us/library/bb536021" target="_blank">WebGetAttribute</a>(UriTemplate = "/changepassword?oldpassword={oldPassword}&newpassword={newPassword}")]
<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> ChangePassword(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> oldPassword,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> newPassword
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/ms576472" target="_blank">OperationContractAttribute</a>>
<<a href="http://msdn2.microsoft.com/en-us/library/bb536021" target="_blank">WebGetAttribute</a>(UriTemplate := "/changepassword?oldpassword={oldPassword}&newpassword={newPassword}")>
Function ChangePassword ( 
	oldPassword As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	newPassword As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/ms576472" target="_blank">OperationContractAttribute</a>]
[<a href="http://msdn2.microsoft.com/en-us/library/bb536021" target="_blank">WebGetAttribute</a>(UriTemplate = L"/changepassword?oldpassword={oldPassword}&newpassword={newPassword}")]
<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> ChangePassword(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ oldPassword, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ newPassword
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/ms576472" target="_blank">OperationContractAttribute</a>>]
[<<a href="http://msdn2.microsoft.com/en-us/library/bb536021" target="_blank">WebGetAttribute</a>(UriTemplate = "/changepassword?oldpassword={oldPassword}&newpassword={newPassword}")>]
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
<a href="T_GSF_Web_Embedded_ISecurityService">ISecurityService Interface</a><br /><a href="N_GSF_Web_Embedded">GSF.Web.Embedded Namespace</a><br />