# UserDataCache.Item Property 
 

Gets or sets <a href="T_GSF_Security_UserData">UserData</a> for given *loginID*.

**Namespace:**&nbsp;<a href="N_GSF_Security">GSF.Security</a><br />**Assembly:**&nbsp;GSF.Security (in GSF.Security.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="T_GSF_Security_UserData">UserData</a> this[
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> loginID
] { get; set; }
```

**VB**<br />
``` VB
Public Default Property Item ( 
	loginID As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
) As <a href="T_GSF_Security_UserData">UserData</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
property <a href="T_GSF_Security_UserData">UserData</a>^ default[<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ loginID] {
	<a href="T_GSF_Security_UserData">UserData</a>^ get (<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ loginID);
	void set (<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ loginID, <a href="T_GSF_Security_UserData">UserData</a>^ value);
}
```

**F#**<br />
``` F#
member Item : <a href="T_GSF_Security_UserData">UserData</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_Item(loginID);
function set_Item(value);
```


#### Parameters
&nbsp;<dl><dt>loginID</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Login ID of associated <a href="T_GSF_Security_UserData">UserData</a> to load or save.</dd></dl>

#### Return Value
Type: <a href="T_GSF_Security_UserData">UserData</a><br />Reference to <a href="T_GSF_Security_UserData">UserData</a> for given *loginID* if found; otherwise `null`.

## See Also


#### Reference
<a href="T_GSF_Security_UserDataCache">UserDataCache Class</a><br /><a href="N_GSF_Security">GSF.Security Namespace</a><br />