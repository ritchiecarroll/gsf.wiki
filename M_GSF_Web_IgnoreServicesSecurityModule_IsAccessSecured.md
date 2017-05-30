# IgnoreServicesSecurityModule.IsAccessSecured Method 
 

Determines if access to the requested *resource* is to be secured.

**Namespace:**&nbsp;<a href="N_GSF_Web">GSF.Web</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected override <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> IsAccessSecured(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> resource
)
```

**VB**<br />
``` VB
Protected Overrides Function IsAccessSecured ( 
	resource As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
protected:
virtual <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> IsAccessSecured(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ resource
) override
```

**F#**<br />
``` F#
abstract IsAccessSecured : 
        resource : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
override IsAccessSecured : 
        resource : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
```

**JavaScript**<br />
``` JavaScript
function IsAccessSecured(resource);
```


#### Parameters
&nbsp;<dl><dt>resource</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Name of the resource being requested.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />True if access to the resource is to be secured, otherwise False.

## See Also


#### Reference
<a href="T_GSF_Web_IgnoreServicesSecurityModule">IgnoreServicesSecurityModule Class</a><br /><a href="N_GSF_Web">GSF.Web Namespace</a><br />