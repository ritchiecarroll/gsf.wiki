# SecurityProviderCache.CurrentProvider Property 
 

Gets or sets the <a href="T_GSF_Security_ISecurityProvider">ISecurityProvider</a> of the current user.

**Namespace:**&nbsp;<a href="N_GSF_Security">GSF.Security</a><br />**Assembly:**&nbsp;GSF.Security (in GSF.Security.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="T_GSF_Security_ISecurityProvider">ISecurityProvider</a> CurrentProvider { get; set; }
```

**VB**<br />
``` VB
Public Shared Property CurrentProvider As <a href="T_GSF_Security_ISecurityProvider">ISecurityProvider</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
static property <a href="T_GSF_Security_ISecurityProvider">ISecurityProvider</a>^ CurrentProvider {
	<a href="T_GSF_Security_ISecurityProvider">ISecurityProvider</a>^ get ();
	void set (<a href="T_GSF_Security_ISecurityProvider">ISecurityProvider</a>^ value);
}
```

**F#**<br />
``` F#
static member CurrentProvider : <a href="T_GSF_Security_ISecurityProvider">ISecurityProvider</a> with get, set

```

**JavaScript**<br />
``` JavaScript
GSF.Security.SecurityProviderCache.get_CurrentProvider = function();
GSF.Security.SecurityProviderCache.set_CurrentProvider = function(value);
```


#### Property Value
Type: <a href="T_GSF_Security_ISecurityProvider">ISecurityProvider</a>

## See Also


#### Reference
<a href="T_GSF_Security_SecurityProviderCache">SecurityProviderCache Class</a><br /><a href="N_GSF_Security">GSF.Security Namespace</a><br />