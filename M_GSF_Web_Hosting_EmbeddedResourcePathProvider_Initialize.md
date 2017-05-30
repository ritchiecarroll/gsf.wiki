# EmbeddedResourcePathProvider.Initialize Method 
 

Initializes the <a href="http://msdn2.microsoft.com/en-us/library/bhesyfec" target="_blank">VirtualPathProvider</a> instance.

**Namespace:**&nbsp;<a href="N_GSF_Web_Hosting">GSF.Web.Hosting</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected override void Initialize()
```

**VB**<br />
``` VB
Protected Overrides Sub Initialize
```

**C++**<br />
``` C++
protected:
virtual void Initialize() override
```

**F#**<br />
``` F#
abstract Initialize : unit -> unit 
override Initialize : unit -> unit 
```

**JavaScript**<br />
``` JavaScript
function Initialize();
```


## Remarks

The set of assemblies configured to provide embedded resource files are queried for <a href="T_GSF_Web_Hosting_EmbeddedResourceFileAttribute">EmbeddedResourceFileAttribute</a> attributes. For each one present, the associated embedded resource is added to the virtual file system served by this provider.


## See Also


#### Reference
<a href="T_GSF_Web_Hosting_EmbeddedResourcePathProvider">EmbeddedResourcePathProvider Class</a><br /><a href="N_GSF_Web_Hosting">GSF.Web.Hosting Namespace</a><br /><a href="T_GSF_Web_Hosting_EmbeddedResourcePathProvider">GSF.Web.Hosting.EmbeddedResourcePathProvider</a><br /><a href="http://msdn2.microsoft.com/en-us/library/ms151597" target="_blank">VirtualPathProvider.Initialize()</a><br />