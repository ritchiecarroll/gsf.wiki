# EmbeddedResourceProvider.Register Method 
 

Registers the <a href="T_GSF_Web_Embedded_EmbeddedResourceProvider">EmbeddedResourceProvider</a> within a <a href="http://msdn2.microsoft.com/en-us/library/1677yx1a" target="_blank">HostingEnvironment</a>.

**Namespace:**&nbsp;<a href="N_GSF_Web_Embedded">GSF.Web.Embedded</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static void Register()
```

**VB**<br />
``` VB
Public Shared Sub Register
```

**C++**<br />
``` C++
public:
static void Register()
```

**F#**<br />
``` F#
static member Register : unit -> unit 

```

**JavaScript**<br />
``` JavaScript
GSF.Web.Embedded.EmbeddedResourceProvider.Register = function();
```


## Remarks
This function will properly register the <a href="T_GSF_Web_Embedded_EmbeddedResourceProvider">EmbeddedResourceProvider</a> even when being run from within a pre-compiled web application.

## See Also


#### Reference
<a href="T_GSF_Web_Embedded_EmbeddedResourceProvider">EmbeddedResourceProvider Class</a><br /><a href="N_GSF_Web_Embedded">GSF.Web.Embedded Namespace</a><br />