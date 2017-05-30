# UserInfo.IsLocalDomain Method 
 

Determines if specified *domain* is the local domain (i.e., local machine).

**Namespace:**&nbsp;<a href="N_GSF_Identity">GSF.Identity</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> IsLocalDomain(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> domain
)
```

**VB**<br />
``` VB
Public Shared Function IsLocalDomain ( 
	domain As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> IsLocalDomain(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ domain
)
```

**F#**<br />
``` F#
static member IsLocalDomain : 
        domain : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Identity.UserInfo.IsLocalDomain = function(domain);
```


#### Parameters
&nbsp;<dl><dt>domain</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Domain name to check.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true`if specified *domain* is the local domain (i.e., local machine); otherwise, `false`.

## See Also


#### Reference
<a href="T_GSF_Identity_UserInfo">UserInfo Class</a><br /><a href="N_GSF_Identity">GSF.Identity Namespace</a><br />