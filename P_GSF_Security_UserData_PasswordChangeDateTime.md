# UserData.PasswordChangeDateTime Property 
 

Gets the UTC date and time when user must change the password.

**Namespace:**&nbsp;<a href="N_GSF_Security">GSF.Security</a><br />**Assembly:**&nbsp;GSF.Security (in GSF.Security.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/hf00byt3" target="_blank">XmlElementAttribute</a>]
[<a href="http://msdn2.microsoft.com/en-us/library/ms574795" target="_blank">DataMemberAttribute</a>(Order = 9)]
public <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> PasswordChangeDateTime { get; set; }
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/hf00byt3" target="_blank">XmlElementAttribute</a>>
<<a href="http://msdn2.microsoft.com/en-us/library/ms574795" target="_blank">DataMemberAttribute</a>(Order := 9)>
Public Property PasswordChangeDateTime As <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/hf00byt3" target="_blank">XmlElementAttribute</a>]
[<a href="http://msdn2.microsoft.com/en-us/library/ms574795" target="_blank">DataMemberAttribute</a>(Order = 9)]
property <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> PasswordChangeDateTime {
	<a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> value);
}
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/hf00byt3" target="_blank">XmlElementAttribute</a>>]
[<<a href="http://msdn2.microsoft.com/en-us/library/ms574795" target="_blank">DataMemberAttribute</a>(Order = 9)>]
member PasswordChangeDateTime : <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_PasswordChangeDateTime();
function set_PasswordChangeDateTime(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a>

## See Also


#### Reference
<a href="T_GSF_Security_UserData">UserData Class</a><br /><a href="N_GSF_Security">GSF.Security Namespace</a><br />