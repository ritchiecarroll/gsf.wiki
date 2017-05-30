# EmbeddedResourcePathProvider.GetCacheDependency Method 
 

Creates a cache dependency based on the specified virtual paths.

**Namespace:**&nbsp;<a href="N_GSF_Web_Hosting">GSF.Web.Hosting</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public override <a href="http://msdn2.microsoft.com/en-us/library/zw8s988s" target="_blank">CacheDependency</a> GetCacheDependency(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> virtualPath,
	<a href="http://msdn2.microsoft.com/en-us/library/h1x9x1b1" target="_blank">IEnumerable</a> virtualPathDependencies,
	<a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> utcStart
)
```

**VB**<br />
``` VB
Public Overrides Function GetCacheDependency ( 
	virtualPath As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	virtualPathDependencies As <a href="http://msdn2.microsoft.com/en-us/library/h1x9x1b1" target="_blank">IEnumerable</a>,
	utcStart As <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/zw8s988s" target="_blank">CacheDependency</a>
```

**C++**<br />
``` C++
public:
virtual <a href="http://msdn2.microsoft.com/en-us/library/zw8s988s" target="_blank">CacheDependency</a>^ GetCacheDependency(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ virtualPath, 
	<a href="http://msdn2.microsoft.com/en-us/library/h1x9x1b1" target="_blank">IEnumerable</a>^ virtualPathDependencies, 
	<a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> utcStart
) override
```

**F#**<br />
``` F#
abstract GetCacheDependency : 
        virtualPath : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        virtualPathDependencies : <a href="http://msdn2.microsoft.com/en-us/library/h1x9x1b1" target="_blank">IEnumerable</a> * 
        utcStart : <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> -> <a href="http://msdn2.microsoft.com/en-us/library/zw8s988s" target="_blank">CacheDependency</a> 
override GetCacheDependency : 
        virtualPath : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        virtualPathDependencies : <a href="http://msdn2.microsoft.com/en-us/library/h1x9x1b1" target="_blank">IEnumerable</a> * 
        utcStart : <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> -> <a href="http://msdn2.microsoft.com/en-us/library/zw8s988s" target="_blank">CacheDependency</a> 
```

**JavaScript**<br />
``` JavaScript
function GetCacheDependency(virtualPath, virtualPathDependencies, utcStart);
```


#### Parameters
&nbsp;<dl><dt>virtualPath</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The path to the primary virtual resource.</dd><dt>virtualPathDependencies</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/h1x9x1b1" target="_blank">System.Collections.IEnumerable</a><br />An array of paths to other resources required by the primary virtual resource.</dd><dt>utcStart</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">System.DateTime</a><br />The UTC time at which the virtual resources were read.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/zw8s988s" target="_blank">CacheDependency</a><br />A <a href="http://msdn2.microsoft.com/en-us/library/zw8s988s" target="_blank">CacheDependency</a> object for the specified virtual resources.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>Thrown if *virtualPath* is a null reference (`Nothing` in Visual Basic).</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8xt94y6e" target="_blank">ArgumentOutOfRangeException</a></td><td>Thrown if *virtualPath* is <a href="http://msdn2.microsoft.com/en-us/library/74wsya52" target="_blank">Empty</a>.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Web_Hosting_EmbeddedResourcePathProvider">EmbeddedResourcePathProvider Class</a><br /><a href="N_GSF_Web_Hosting">GSF.Web.Hosting Namespace</a><br /><a href="T_GSF_Web_Hosting_EmbeddedResourcePathProvider">GSF.Web.Hosting.EmbeddedResourcePathProvider</a><br /><a href="http://msdn2.microsoft.com/en-us/library/y37x5yeh" target="_blank">VirtualPathProvider.GetCacheDependency(String, IEnumerable, DateTime)</a><br />