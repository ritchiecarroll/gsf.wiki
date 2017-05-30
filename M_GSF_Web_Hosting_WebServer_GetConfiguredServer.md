# WebServer.GetConfiguredServer Method 
 

Gets a shared <a href="T_GSF_Web_Hosting_WebServer">WebServer</a> instance created based on configured options defined in the specified *settingsCategory*.

**Namespace:**&nbsp;<a href="N_GSF_Web_Hosting">GSF.Web.Hosting</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="T_GSF_Web_Hosting_WebServer">WebServer</a> GetConfiguredServer(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> settingsCategory = null,
	<a href="T_GSF_Web_Model_IRazorEngine">IRazorEngine</a> razorEngineCS = null,
	<a href="T_GSF_Web_Model_IRazorEngine">IRazorEngine</a> razorEngineVB = null
)
```

**VB**<br />
``` VB
Public Shared Function GetConfiguredServer ( 
	Optional settingsCategory As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> = Nothing,
	Optional razorEngineCS As <a href="T_GSF_Web_Model_IRazorEngine">IRazorEngine</a> = Nothing,
	Optional razorEngineVB As <a href="T_GSF_Web_Model_IRazorEngine">IRazorEngine</a> = Nothing
) As <a href="T_GSF_Web_Hosting_WebServer">WebServer</a>
```

**C++**<br />
``` C++
public:
static <a href="T_GSF_Web_Hosting_WebServer">WebServer</a>^ GetConfiguredServer(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ settingsCategory = nullptr, 
	<a href="T_GSF_Web_Model_IRazorEngine">IRazorEngine</a>^ razorEngineCS = nullptr, 
	<a href="T_GSF_Web_Model_IRazorEngine">IRazorEngine</a>^ razorEngineVB = nullptr
)
```

**F#**<br />
``` F#
static member GetConfiguredServer : 
        ?settingsCategory : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ?razorEngineCS : <a href="T_GSF_Web_Model_IRazorEngine">IRazorEngine</a> * 
        ?razorEngineVB : <a href="T_GSF_Web_Model_IRazorEngine">IRazorEngine</a> 
(* Defaults:
        let _settingsCategory = defaultArg settingsCategory null
        let _razorEngineCS = defaultArg razorEngineCS null
        let _razorEngineVB = defaultArg razorEngineVB null
*)
-> <a href="T_GSF_Web_Hosting_WebServer">WebServer</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Web.Hosting.WebServer.GetConfiguredServer = function(settingsCategory, razorEngineCS, razorEngineVB);
```


#### Parameters
&nbsp;<dl><dt>settingsCategory (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Settings category to use for web server options; defaults to "systemSettings".</dd><dt>razorEngineCS (Optional)</dt><dd>Type: <a href="T_GSF_Web_Model_IRazorEngine">GSF.Web.Model.IRazorEngine</a><br />Razor engine instance for .cshtml templates; uses default instance if not provided.</dd><dt>razorEngineVB (Optional)</dt><dd>Type: <a href="T_GSF_Web_Model_IRazorEngine">GSF.Web.Model.IRazorEngine</a><br />Razor engine instance for .vbhtml templates; uses default instance if not provided.</dd></dl>

#### Return Value
Type: <a href="T_GSF_Web_Hosting_WebServer">WebServer</a><br />Shared <a href="T_GSF_Web_Hosting_WebServer">WebServer</a> instance created based on configured options.

## See Also


#### Reference
<a href="T_GSF_Web_Hosting_WebServer">WebServer Class</a><br /><a href="N_GSF_Web_Hosting">GSF.Web.Hosting Namespace</a><br />