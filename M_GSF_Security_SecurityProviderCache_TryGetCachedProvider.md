# SecurityProviderCache.TryGetCachedProvider Method 
 

Attempts to get cached <a href="T_GSF_Security_ISecurityProvider">ISecurityProvider</a> for the given *username*.

**Namespace:**&nbsp;<a href="N_GSF_Security">GSF.Security</a><br />**Assembly:**&nbsp;GSF.Security (in GSF.Security.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> TryGetCachedProvider(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> username,
	out <a href="T_GSF_Security_ISecurityProvider">ISecurityProvider</a> provider
)
```

**VB**<br />
``` VB
Public Shared Function TryGetCachedProvider ( 
	username As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	<<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>> ByRef provider As <a href="T_GSF_Security_ISecurityProvider">ISecurityProvider</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> TryGetCachedProvider(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ username, 
	[<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>] <a href="T_GSF_Security_ISecurityProvider">ISecurityProvider</a>^% provider
)
```

**F#**<br />
``` F#
static member TryGetCachedProvider : 
        username : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        provider : <a href="T_GSF_Security_ISecurityProvider">ISecurityProvider</a> byref -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Security.SecurityProviderCache.TryGetCachedProvider = function(username, provider);
```


#### Parameters
&nbsp;<dl><dt>username</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Name of the user.</dd><dt>provider</dt><dd>Type: <a href="T_GSF_Security_ISecurityProvider">GSF.Security.ISecurityProvider</a><br />Security provider to return.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />True if provider is cached; false otherwise.

## See Also


#### Reference
<a href="T_GSF_Security_SecurityProviderCache">SecurityProviderCache Class</a><br /><a href="N_GSF_Security">GSF.Security Namespace</a><br />