# UserAccount.DefaultNodeID Property 
 

Default Node ID field.

**Namespace:**&nbsp;<a href="N_GSF_Security_Model">GSF.Security.Model</a><br />**Assembly:**&nbsp;GSF.Security (in GSF.Security.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/cc679203" target="_blank">RequiredAttribute</a>]
[<a href="T_GSF_ComponentModel_DefaultValueExpressionAttribute">DefaultValueExpressionAttribute</a>("AdoSecurityProvider.DefaultNodeID", Cached = true)]
public <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> DefaultNodeID { get; set; }
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/cc679203" target="_blank">RequiredAttribute</a>>
<<a href="T_GSF_ComponentModel_DefaultValueExpressionAttribute">DefaultValueExpressionAttribute</a>("AdoSecurityProvider.DefaultNodeID", Cached := true)>
Public Property DefaultNodeID As <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/cc679203" target="_blank">RequiredAttribute</a>]
[<a href="T_GSF_ComponentModel_DefaultValueExpressionAttribute">DefaultValueExpressionAttribute</a>(L"AdoSecurityProvider.DefaultNodeID", Cached = true)]
property <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> DefaultNodeID {
	<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> value);
}
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/cc679203" target="_blank">RequiredAttribute</a>>]
[<<a href="T_GSF_ComponentModel_DefaultValueExpressionAttribute">DefaultValueExpressionAttribute</a>("AdoSecurityProvider.DefaultNodeID", Cached = true)>]
member DefaultNodeID : <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_DefaultNodeID();
function set_DefaultNodeID(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>

## See Also


#### Reference
<a href="T_GSF_Security_Model_UserAccount">UserAccount Class</a><br /><a href="N_GSF_Security_Model">GSF.Security.Model Namespace</a><br />