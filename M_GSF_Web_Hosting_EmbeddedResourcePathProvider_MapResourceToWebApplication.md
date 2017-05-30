# EmbeddedResourcePathProvider.MapResourceToWebApplication Method 
 

Maps an embedded resource ID into a web application relative path (~/path).

**Namespace:**&nbsp;<a href="N_GSF_Web_Hosting">GSF.Web.Hosting</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected static <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> MapResourceToWebApplication(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> baseNamespace,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> resourcePath
)
```

**VB**<br />
``` VB
Protected Shared Function MapResourceToWebApplication ( 
	baseNamespace As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	resourcePath As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
```

**C++**<br />
``` C++
protected:
static <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ MapResourceToWebApplication(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ baseNamespace, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ resourcePath
)
```

**F#**<br />
``` F#
static member MapResourceToWebApplication : 
        baseNamespace : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        resourcePath : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Web.Hosting.EmbeddedResourcePathProvider.MapResourceToWebApplication = function(baseNamespace, resourcePath);
```


#### Parameters
&nbsp;<dl><dt>baseNamespace</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The base namespace of the resource to map.</dd><dt>resourcePath</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The fully qualified embedded resource path to map.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />The mapped path of the resource into the web application.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>Thrown if *baseNamespace* or *resourcePath* is a null reference (`Nothing` in Visual Basic).</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>Thrown if *baseNamespace* or *resourcePath*:
&nbsp;<ul><li>Is <a href="http://msdn2.microsoft.com/en-us/library/74wsya52" target="_blank">Empty</a>.</li><li>Start or end with period.</li><li>Contain two or more periods together (like `MyNamespace..MySubnamespace`).</li></ul></td></tr></table>

## Remarks

The *baseNamespace* is stripped from the front of the *resourcePath* and all but the last period in the remaining *resourcePath* is replaced with the directory separator character ('/'). Finally, that path is mapped into a web application relative path.

The filename being mapped must have an extension associated with it, and that extension may not have a period in it. Only one period will be kept in the mapped filename - others will be assumed to be directory separators. If a filename has multiple extensions (i.e., `My.Custom.config`), it will not map properly - it will end up being `~/My/Custom.config`.

If *baseNamespace* does not occur at the start of the *resourcePath*, an <a href="http://msdn2.microsoft.com/en-us/library/2asft85a" target="_blank">InvalidOperationException</a> is thrown.


## Examples

Given a *baseNamespace* of `MyNamespace`, this method will process *resourcePath* as follows:
&nbsp;<table><tr><th>*resourcePath* value</th><th>Mapping in Web App</th></tr><tr><td>`MyNamespace.Config.MyFile.config`</td><td>`~/Config/MyFile.config`</td></tr><tr><td>`MyNamespace.MyPage.aspx`</td><td>`~/MyPage.aspx`</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Web_Hosting_EmbeddedResourcePathProvider">EmbeddedResourcePathProvider Class</a><br /><a href="N_GSF_Web_Hosting">GSF.Web.Hosting Namespace</a><br /><a href="T_GSF_Web_Hosting_EmbeddedResourcePathProvider">GSF.Web.Hosting.EmbeddedResourcePathProvider</a><br />