# UserData.IsLockedOut Property 
 

Gets a boolean value that indicates whether the user account has been locked due to numerous unsuccessful login attempts.

**Namespace:**&nbsp;<a href="N_GSF_Security">GSF.Security</a><br />**Assembly:**&nbsp;GSF.Security (in GSF.Security.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/hf00byt3" target="_blank">XmlElementAttribute</a>]
[<a href="http://msdn2.microsoft.com/en-us/library/ms574795" target="_blank">DataMemberAttribute</a>(Order = 14)]
public <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> IsLockedOut { get; set; }
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/hf00byt3" target="_blank">XmlElementAttribute</a>>
<<a href="http://msdn2.microsoft.com/en-us/library/ms574795" target="_blank">DataMemberAttribute</a>(Order := 14)>
Public Property IsLockedOut As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/hf00byt3" target="_blank">XmlElementAttribute</a>]
[<a href="http://msdn2.microsoft.com/en-us/library/ms574795" target="_blank">DataMemberAttribute</a>(Order = 14)]
property <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> IsLockedOut {
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> value);
}
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/hf00byt3" target="_blank">XmlElementAttribute</a>>]
[<<a href="http://msdn2.microsoft.com/en-us/library/ms574795" target="_blank">DataMemberAttribute</a>(Order = 14)>]
member IsLockedOut : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_IsLockedOut();
function set_IsLockedOut(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>

## See Also


#### Reference
<a href="T_GSF_Security_UserData">UserData Class</a><br /><a href="N_GSF_Security">GSF.Security Namespace</a><br />