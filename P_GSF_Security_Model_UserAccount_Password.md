# UserAccount.Password Property 
 

Password field - stores password hash for DB authentication only.

**Namespace:**&nbsp;<a href="N_GSF_Security_Model">GSF.Security.Model</a><br />**Assembly:**&nbsp;GSF.Security (in GSF.Security.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/cc679203" target="_blank">RequiredAttribute</a>]
[<a href="http://msdn2.microsoft.com/en-us/library/cc679251" target="_blank">StringLengthAttribute</a>(200)]
public <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> Password { get; set; }
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/cc679203" target="_blank">RequiredAttribute</a>>
<<a href="http://msdn2.microsoft.com/en-us/library/cc679251" target="_blank">StringLengthAttribute</a>(200)>
Public Property Password As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/cc679203" target="_blank">RequiredAttribute</a>]
[<a href="http://msdn2.microsoft.com/en-us/library/cc679251" target="_blank">StringLengthAttribute</a>(200)]
property <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ Password {
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ value);
}
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/cc679203" target="_blank">RequiredAttribute</a>>]
[<<a href="http://msdn2.microsoft.com/en-us/library/cc679251" target="_blank">StringLengthAttribute</a>(200)>]
member Password : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_Password();
function set_Password(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>

## See Also


#### Reference
<a href="T_GSF_Security_Model_UserAccount">UserAccount Class</a><br /><a href="N_GSF_Security_Model">GSF.Security.Model Namespace</a><br />