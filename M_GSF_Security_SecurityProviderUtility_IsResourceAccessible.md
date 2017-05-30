# SecurityProviderUtility.IsResourceAccessible Method 
 

Determines if the current user, as defined by the <a href="http://msdn2.microsoft.com/en-us/library/075dt2hk" target="_blank">CurrentPrincipal</a>, has permission to access the specified *resource* based on settings in the config file.

**Namespace:**&nbsp;<a href="N_GSF_Security">GSF.Security</a><br />**Assembly:**&nbsp;GSF.Security (in GSF.Security.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> IsResourceAccessible(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> resource
)
```

**VB**<br />
``` VB
Public Shared Function IsResourceAccessible ( 
	resource As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> IsResourceAccessible(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ resource
)
```

**F#**<br />
``` F#
static member IsResourceAccessible : 
        resource : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Security.SecurityProviderUtility.IsResourceAccessible = function(resource);
```


#### Parameters
&nbsp;<dl><dt>resource</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Name of the resource to be checked.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the current user has permission to access the *resource*; otherwise false.

## See Also


#### Reference
<a href="T_GSF_Security_SecurityProviderUtility">SecurityProviderUtility Class</a><br /><a href="N_GSF_Security">GSF.Security Namespace</a><br />