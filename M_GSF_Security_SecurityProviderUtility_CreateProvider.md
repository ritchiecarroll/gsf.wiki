# SecurityProviderUtility.CreateProvider Method 
 

Creates a new <a href="T_GSF_Security_ISecurityProvider">ISecurityProvider</a> based on the settings in the config file.

**Namespace:**&nbsp;<a href="N_GSF_Security">GSF.Security</a><br />**Assembly:**&nbsp;GSF.Security (in GSF.Security.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="T_GSF_Security_ISecurityProvider">ISecurityProvider</a> CreateProvider(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> username
)
```

**VB**<br />
``` VB
Public Shared Function CreateProvider ( 
	username As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
) As <a href="T_GSF_Security_ISecurityProvider">ISecurityProvider</a>
```

**C++**<br />
``` C++
public:
static <a href="T_GSF_Security_ISecurityProvider">ISecurityProvider</a>^ CreateProvider(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ username
)
```

**F#**<br />
``` F#
static member CreateProvider : 
        username : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> <a href="T_GSF_Security_ISecurityProvider">ISecurityProvider</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Security.SecurityProviderUtility.CreateProvider = function(username);
```


#### Parameters
&nbsp;<dl><dt>username</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Username of the user for whom the <a href="T_GSF_Security_ISecurityProvider">ISecurityProvider</a> is to be created.</dd></dl>

#### Return Value
Type: <a href="T_GSF_Security_ISecurityProvider">ISecurityProvider</a><br />An object that implements <a href="T_GSF_Security_ISecurityProvider">ISecurityProvider</a>.

## See Also


#### Reference
<a href="T_GSF_Security_SecurityProviderUtility">SecurityProviderUtility Class</a><br /><a href="N_GSF_Security">GSF.Security Namespace</a><br />