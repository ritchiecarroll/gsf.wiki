# EmbeddedResourceFileAttribute.ResourceNamespace Property 
 

Gets the namespace for the embedded resource.

**Namespace:**&nbsp;<a href="N_GSF_Web_Hosting">GSF.Web.Hosting</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> ResourceNamespace { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property ResourceNamespace As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
	Get
```

**C++**<br />
``` C++
public:
property <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ ResourceNamespace {
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ get ();
}
```

**F#**<br />
``` F#
member ResourceNamespace : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> with get

```

**JavaScript**<br />
``` JavaScript
function get_ResourceNamespace();

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />A <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> with the embedded resource namespace.

## Remarks

This namespace will be removed from the full <a href="P_GSF_Web_Hosting_EmbeddedResourceFileAttribute_ResourcePath">ResourcePath</a> to create the virtual application path for the resource.


## See Also


#### Reference
<a href="T_GSF_Web_Hosting_EmbeddedResourceFileAttribute">EmbeddedResourceFileAttribute Class</a><br /><a href="N_GSF_Web_Hosting">GSF.Web.Hosting Namespace</a><br /><a href="T_GSF_Web_Hosting_EmbeddedResourceFileAttribute">GSF.Web.Hosting.EmbeddedResourceFileAttribute</a><br />