# SecurityModule.Redirect Method 
 

Redirects the client browser based on the specified *httpStatusCode*

**Namespace:**&nbsp;<a href="N_GSF_Web">GSF.Web</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual void Redirect(
	<a href="http://msdn2.microsoft.com/en-us/library/f92ssyy1" target="_blank">HttpStatusCode</a> httpStatusCode
)
```

**VB**<br />
``` VB
Protected Overridable Sub Redirect ( 
	httpStatusCode As <a href="http://msdn2.microsoft.com/en-us/library/f92ssyy1" target="_blank">HttpStatusCode</a>
)
```

**C++**<br />
``` C++
protected:
virtual void Redirect(
	<a href="http://msdn2.microsoft.com/en-us/library/f92ssyy1" target="_blank">HttpStatusCode</a> httpStatusCode
)
```

**F#**<br />
``` F#
abstract Redirect : 
        httpStatusCode : <a href="http://msdn2.microsoft.com/en-us/library/f92ssyy1" target="_blank">HttpStatusCode</a> -> unit 
override Redirect : 
        httpStatusCode : <a href="http://msdn2.microsoft.com/en-us/library/f92ssyy1" target="_blank">HttpStatusCode</a> -> unit 
```

**JavaScript**<br />
``` JavaScript
function Redirect(httpStatusCode);
```


#### Parameters
&nbsp;<dl><dt>httpStatusCode</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/f92ssyy1" target="_blank">System.Net.HttpStatusCode</a><br /><a href="http://msdn2.microsoft.com/en-us/library/f92ssyy1" target="_blank">HttpStatusCode</a> to be used for the redirect.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Web_SecurityModule">SecurityModule Class</a><br /><a href="N_GSF_Web">GSF.Web Namespace</a><br />