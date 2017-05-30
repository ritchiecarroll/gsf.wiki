# SecurityProviderCache.ValidateCurrentProvider Method 
 

Validates that current provider is ready, creating it if necessary.

**Namespace:**&nbsp;<a href="N_GSF_Security">GSF.Security</a><br />**Assembly:**&nbsp;GSF.Security (in GSF.Security.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static void ValidateCurrentProvider(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> username = null
)
```

**VB**<br />
``` VB
Public Shared Sub ValidateCurrentProvider ( 
	Optional username As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> = Nothing
)
```

**C++**<br />
``` C++
public:
static void ValidateCurrentProvider(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ username = nullptr
)
```

**F#**<br />
``` F#
static member ValidateCurrentProvider : 
        ?username : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> 
(* Defaults:
        let _username = defaultArg username null
*)
-> unit 

```

**JavaScript**<br />
``` JavaScript
GSF.Security.SecurityProviderCache.ValidateCurrentProvider = function(username);
```


#### Parameters
&nbsp;<dl><dt>username (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />User name of the user for whom the<a href="T_GSF_Security_ISecurityProvider">ISecurityProvider</a> is to be created; defaults to current user.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Security_SecurityProviderCache">SecurityProviderCache Class</a><br /><a href="N_GSF_Security">GSF.Security Namespace</a><br />