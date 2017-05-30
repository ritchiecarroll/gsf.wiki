# UserData.Password Property 
 

Gets the user's password.

**Namespace:**&nbsp;<a href="N_GSF_Security">GSF.Security</a><br />**Assembly:**&nbsp;GSF.Security (in GSF.Security.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/hf00byt3" target="_blank">XmlElementAttribute</a>]
[<a href="http://msdn2.microsoft.com/en-us/library/ms574795" target="_blank">DataMemberAttribute</a>(Order = 1)]
public <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> Password { get; set; }
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/hf00byt3" target="_blank">XmlElementAttribute</a>>
<<a href="http://msdn2.microsoft.com/en-us/library/ms574795" target="_blank">DataMemberAttribute</a>(Order := 1)>
Public Property Password As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/hf00byt3" target="_blank">XmlElementAttribute</a>]
[<a href="http://msdn2.microsoft.com/en-us/library/ms574795" target="_blank">DataMemberAttribute</a>(Order = 1)]
property <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ Password {
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ value);
}
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/hf00byt3" target="_blank">XmlElementAttribute</a>>]
[<<a href="http://msdn2.microsoft.com/en-us/library/ms574795" target="_blank">DataMemberAttribute</a>(Order = 1)>]
member Password : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_Password();
function set_Password(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>

## Remarks
This field is only used to store hashed user passwords which are stored in the database.

## See Also


#### Reference
<a href="T_GSF_Security_UserData">UserData Class</a><br /><a href="N_GSF_Security">GSF.Security Namespace</a><br />