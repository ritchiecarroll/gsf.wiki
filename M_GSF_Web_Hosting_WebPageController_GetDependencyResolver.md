# WebPageController.GetDependencyResolver Method 
 

Gets a dependency resolver.

**Namespace:**&nbsp;<a href="N_GSF_Web_Hosting">GSF.Web.Hosting</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/hh969144" target="_blank">IDependencyResolver</a> GetDependencyResolver(
	<a href="T_GSF_Web_Hosting_WebServer">WebServer</a> webServer,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> defaultWebPage = null,
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> model = null,
	<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> modelType = null,
	<a href="T_GSF_Data_AdoDataConnection">AdoDataConnection</a> connection = null
)
```

**VB**<br />
``` VB
Public Shared Function GetDependencyResolver ( 
	webServer As <a href="T_GSF_Web_Hosting_WebServer">WebServer</a>,
	Optional defaultWebPage As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> = Nothing,
	Optional model As <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> = Nothing,
	Optional modelType As <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> = Nothing,
	Optional connection As <a href="T_GSF_Data_AdoDataConnection">AdoDataConnection</a> = Nothing
) As <a href="http://msdn2.microsoft.com/en-us/library/hh969144" target="_blank">IDependencyResolver</a>
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/hh969144" target="_blank">IDependencyResolver</a>^ GetDependencyResolver(
	<a href="T_GSF_Web_Hosting_WebServer">WebServer</a>^ webServer, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ defaultWebPage = nullptr, 
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^ model = nullptr, 
	<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>^ modelType = nullptr, 
	<a href="T_GSF_Data_AdoDataConnection">AdoDataConnection</a>^ connection = nullptr
)
```

**F#**<br />
``` F#
static member GetDependencyResolver : 
        webServer : <a href="T_GSF_Web_Hosting_WebServer">WebServer</a> * 
        ?defaultWebPage : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ?model : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> * 
        ?modelType : <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> * 
        ?connection : <a href="T_GSF_Data_AdoDataConnection">AdoDataConnection</a> 
(* Defaults:
        let _defaultWebPage = defaultArg defaultWebPage null
        let _model = defaultArg model null
        let _modelType = defaultArg modelType null
        let _connection = defaultArg connection null
*)
-> <a href="http://msdn2.microsoft.com/en-us/library/hh969144" target="_blank">IDependencyResolver</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Web.Hosting.WebPageController.GetDependencyResolver = function(webServer, defaultWebPage, model, modelType, connection);
```


#### Parameters
&nbsp;<dl><dt>webServer</dt><dd>Type: <a href="T_GSF_Web_Hosting_WebServer">GSF.Web.Hosting.WebServer</a><br /><a href="P_GSF_Web_Hosting_WebPageController_WebServer">WebServer</a> instance to use for controller; uses default instance if not provided.</dd><dt>defaultWebPage (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Default web page name to use for controller; uses "index.html" if not provided.</dd><dt>model (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />Reference to model to use when rendering Razor templates, if any.</dd><dt>modelType (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">System.Type</a><br />Type of *model*, if any.</dd><dt>connection (Optional)</dt><dd>Type: <a href="T_GSF_Data_AdoDataConnection">GSF.Data.AdoDataConnection</a><br /><a href="T_GSF_Data_AdoDataConnection">AdoDataConnection</a> to use, if any.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/hh969144" target="_blank">IDependencyResolver</a><br />Dependency resolver for the specified parameters.

## See Also


#### Reference
<a href="T_GSF_Web_Hosting_WebPageController">WebPageController Class</a><br /><a href="N_GSF_Web_Hosting">GSF.Web.Hosting Namespace</a><br />