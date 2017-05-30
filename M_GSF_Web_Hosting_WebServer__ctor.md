# WebServer Constructor 
 

Creates a new <a href="T_GSF_Web_Hosting_WebServer">WebServer</a>.

**Namespace:**&nbsp;<a href="N_GSF_Web_Hosting">GSF.Web.Hosting</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public WebServer(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> webRootPath = null,
	<a href="T_GSF_Web_Model_IRazorEngine">IRazorEngine</a> razorEngineCS = null,
	<a href="T_GSF_Web_Model_IRazorEngine">IRazorEngine</a> razorEngineVB = null
)
```

**VB**<br />
``` VB
Public Sub New ( 
	Optional webRootPath As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> = Nothing,
	Optional razorEngineCS As <a href="T_GSF_Web_Model_IRazorEngine">IRazorEngine</a> = Nothing,
	Optional razorEngineVB As <a href="T_GSF_Web_Model_IRazorEngine">IRazorEngine</a> = Nothing
)
```

**C++**<br />
``` C++
public:
WebServer(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ webRootPath = nullptr, 
	<a href="T_GSF_Web_Model_IRazorEngine">IRazorEngine</a>^ razorEngineCS = nullptr, 
	<a href="T_GSF_Web_Model_IRazorEngine">IRazorEngine</a>^ razorEngineVB = nullptr
)
```

**F#**<br />
``` F#
new : 
        ?webRootPath : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ?razorEngineCS : <a href="T_GSF_Web_Model_IRazorEngine">IRazorEngine</a> * 
        ?razorEngineVB : <a href="T_GSF_Web_Model_IRazorEngine">IRazorEngine</a> 
(* Defaults:
        let _webRootPath = defaultArg webRootPath null
        let _razorEngineCS = defaultArg razorEngineCS null
        let _razorEngineVB = defaultArg razorEngineVB null
*)
-> WebServer
```

**JavaScript**<br />
``` JavaScript
GSF.Web.Hosting.WebServer = function(webRootPath, razorEngineCS, razorEngineVB);
```


#### Parameters
&nbsp;<dl><dt>webRootPath (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Root path for web server; defaults to template path for *razorEngineCS*.</dd><dt>razorEngineCS (Optional)</dt><dd>Type: <a href="T_GSF_Web_Model_IRazorEngine">GSF.Web.Model.IRazorEngine</a><br />Razor engine instance for .cshtml templates; uses default instance if not provided.</dd><dt>razorEngineVB (Optional)</dt><dd>Type: <a href="T_GSF_Web_Model_IRazorEngine">GSF.Web.Model.IRazorEngine</a><br />Razor engine instance for .vbhtml templates; uses default instance if not provided.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Web_Hosting_WebServer">WebServer Class</a><br /><a href="N_GSF_Web_Hosting">GSF.Web.Hosting Namespace</a><br />