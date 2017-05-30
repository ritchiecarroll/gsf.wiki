# UserData.Groups Property 
 

Gets a read-only list of all the groups the user belongs to.

**Namespace:**&nbsp;<a href="N_GSF_Security">GSF.Security</a><br />**Assembly:**&nbsp;GSF.Security (in GSF.Security.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/t67f0789" target="_blank">XmlArrayAttribute</a>]
[<a href="http://msdn2.microsoft.com/en-us/library/ck99b660" target="_blank">XmlArrayItemAttribute</a>("Group")]
[<a href="http://msdn2.microsoft.com/en-us/library/ms574795" target="_blank">DataMemberAttribute</a>(Order = 16)]
public <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>> Groups { get; set; }
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/t67f0789" target="_blank">XmlArrayAttribute</a>>
<<a href="http://msdn2.microsoft.com/en-us/library/ck99b660" target="_blank">XmlArrayItemAttribute</a>("Group")>
<<a href="http://msdn2.microsoft.com/en-us/library/ms574795" target="_blank">DataMemberAttribute</a>(Order := 16)>
Public Property Groups As <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>)
	Get
	Set
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/t67f0789" target="_blank">XmlArrayAttribute</a>]
[<a href="http://msdn2.microsoft.com/en-us/library/ck99b660" target="_blank">XmlArrayItemAttribute</a>(L"Group")]
[<a href="http://msdn2.microsoft.com/en-us/library/ms574795" target="_blank">DataMemberAttribute</a>(Order = 16)]
property <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^>^ Groups {
	<a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^>^ get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^>^ value);
}
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/t67f0789" target="_blank">XmlArrayAttribute</a>>]
[<<a href="http://msdn2.microsoft.com/en-us/library/ck99b660" target="_blank">XmlArrayItemAttribute</a>("Group")>]
[<<a href="http://msdn2.microsoft.com/en-us/library/ms574795" target="_blank">DataMemberAttribute</a>(Order = 16)>]
member Groups : <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_Groups();
function set_Groups(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>)

## See Also


#### Reference
<a href="T_GSF_Security_UserData">UserData Class</a><br /><a href="N_GSF_Security">GSF.Security Namespace</a><br />