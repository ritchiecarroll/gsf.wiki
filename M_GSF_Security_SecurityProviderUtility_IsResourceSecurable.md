# SecurityProviderUtility.IsResourceSecurable Method 
 

Determines if the specified *resource* is to be secured based on settings in the config file.

**Namespace:**&nbsp;<a href="N_GSF_Security">GSF.Security</a><br />**Assembly:**&nbsp;GSF.Security (in GSF.Security.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> IsResourceSecurable(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> resource
)
```

**VB**<br />
``` VB
Public Shared Function IsResourceSecurable ( 
	resource As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> IsResourceSecurable(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ resource
)
```

**F#**<br />
``` F#
static member IsResourceSecurable : 
        resource : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Security.SecurityProviderUtility.IsResourceSecurable = function(resource);
```


#### Parameters
&nbsp;<dl><dt>resource</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Name of the resource to be checked.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the *resource* is to be secured; otherwise false/

## See Also


#### Reference
<a href="T_GSF_Security_SecurityProviderUtility">SecurityProviderUtility Class</a><br /><a href="N_GSF_Security">GSF.Security Namespace</a><br />