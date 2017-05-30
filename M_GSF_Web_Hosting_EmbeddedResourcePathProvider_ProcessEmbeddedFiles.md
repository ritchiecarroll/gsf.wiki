# EmbeddedResourcePathProvider.ProcessEmbeddedFiles Method 
 

Reads in the embedded files from an assembly an processes them into the virtual file system.

**Namespace:**&nbsp;<a href="N_GSF_Web_Hosting">GSF.Web.Hosting</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual void ProcessEmbeddedFiles(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> assemblyName
)
```

**VB**<br />
``` VB
Protected Overridable Sub ProcessEmbeddedFiles ( 
	assemblyName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
)
```

**C++**<br />
``` C++
protected:
virtual void ProcessEmbeddedFiles(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ assemblyName
)
```

**F#**<br />
``` F#
abstract ProcessEmbeddedFiles : 
        assemblyName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> unit 
override ProcessEmbeddedFiles : 
        assemblyName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> unit 
```

**JavaScript**<br />
``` JavaScript
function ProcessEmbeddedFiles(assemblyName);
```


#### Parameters
&nbsp;<dl><dt>assemblyName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The name of the <a href="http://msdn2.microsoft.com/en-us/library/xbe1wdx9" target="_blank">Assembly</a> to load and process.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>Thrown if *assemblyName* is a null reference (`Nothing` in Visual Basic).</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>Thrown if *assemblyName* is <a href="http://msdn2.microsoft.com/en-us/library/74wsya52" target="_blank">Empty</a>.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/dzyy5k3x" target="_blank">FileNotFoundException</a></td><td>Thrown if the <a href="http://msdn2.microsoft.com/en-us/library/xbe1wdx9" target="_blank">Assembly</a> indicated by *assemblyName* is not found.</td></tr></table>

## Remarks

The *assemblyName* will be passed to <a href="http://msdn2.microsoft.com/en-us/library/ky3942xh" target="_blank">Load(String)</a> so the associated assembly can be processed. If the assembly is not found, a <a href="http://msdn2.microsoft.com/en-us/library/dzyy5k3x" target="_blank">FileNotFoundException</a> is thrown.

Once the assembly is retrieved, it is queried for <a href="T_GSF_Web_Hosting_EmbeddedResourceFileAttribute">EmbeddedResourceFileAttribute</a> instances. For each one found, the associated resources are processed into virtual files that will be stored in <a href="P_GSF_Web_Hosting_EmbeddedResourcePathProvider_Files">Files</a> for later use.


## See Also


#### Reference
<a href="T_GSF_Web_Hosting_EmbeddedResourcePathProvider">EmbeddedResourcePathProvider Class</a><br /><a href="N_GSF_Web_Hosting">GSF.Web.Hosting Namespace</a><br /><a href="T_GSF_Web_Hosting_EmbeddedResourcePathProvider">GSF.Web.Hosting.EmbeddedResourcePathProvider</a><br /><a href="M_GSF_Web_Hosting_EmbeddedResourcePathProvider_Initialize">EmbeddedResourcePathProvider.Initialize()</a><br />