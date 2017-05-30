# WebServer.RenderResponse Method 
 

Renders an HTTP response for a given request.

**Namespace:**&nbsp;<a href="N_GSF_Web_Hosting">GSF.Web.Hosting</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/dd321424" target="_blank">Task</a><<a href="http://msdn2.microsoft.com/en-us/library/hh159046" target="_blank">HttpResponseMessage</a>> RenderResponse(
	<a href="http://msdn2.microsoft.com/en-us/library/hh159020" target="_blank">HttpRequestMessage</a> request,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> pageName,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> isPost,
	<a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">CancellationToken</a> cancellationToken,
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> model = null,
	<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> modelType = null,
	<a href="T_GSF_Data_AdoDataConnection">AdoDataConnection</a> database = null
)
```

**VB**<br />
``` VB
Public Function RenderResponse ( 
	request As <a href="http://msdn2.microsoft.com/en-us/library/hh159020" target="_blank">HttpRequestMessage</a>,
	pageName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	isPost As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>,
	cancellationToken As <a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">CancellationToken</a>,
	Optional model As <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> = Nothing,
	Optional modelType As <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> = Nothing,
	Optional database As <a href="T_GSF_Data_AdoDataConnection">AdoDataConnection</a> = Nothing
) As <a href="http://msdn2.microsoft.com/en-us/library/dd321424" target="_blank">Task</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/hh159046" target="_blank">HttpResponseMessage</a>)
```

**C++**<br />
``` C++
public:
<a href="http://msdn2.microsoft.com/en-us/library/dd321424" target="_blank">Task</a><<a href="http://msdn2.microsoft.com/en-us/library/hh159046" target="_blank">HttpResponseMessage</a>^>^ RenderResponse(
	<a href="http://msdn2.microsoft.com/en-us/library/hh159020" target="_blank">HttpRequestMessage</a>^ request, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ pageName, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> isPost, 
	<a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">CancellationToken</a> cancellationToken, 
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^ model = nullptr, 
	<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>^ modelType = nullptr, 
	<a href="T_GSF_Data_AdoDataConnection">AdoDataConnection</a>^ database = nullptr
)
```

**F#**<br />
``` F#
member RenderResponse : 
        request : <a href="http://msdn2.microsoft.com/en-us/library/hh159020" target="_blank">HttpRequestMessage</a> * 
        pageName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        isPost : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> * 
        cancellationToken : <a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">CancellationToken</a> * 
        ?model : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> * 
        ?modelType : <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> * 
        ?database : <a href="T_GSF_Data_AdoDataConnection">AdoDataConnection</a> 
(* Defaults:
        let _model = defaultArg model null
        let _modelType = defaultArg modelType null
        let _database = defaultArg database null
*)
-> <a href="http://msdn2.microsoft.com/en-us/library/dd321424" target="_blank">Task</a><<a href="http://msdn2.microsoft.com/en-us/library/hh159046" target="_blank">HttpResponseMessage</a>> 

```

**JavaScript**<br />
``` JavaScript
function RenderResponse(request, pageName, isPost, cancellationToken, model, modelType, database);
```


#### Parameters
&nbsp;<dl><dt>request</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/hh159020" target="_blank">System.Net.Http.HttpRequestMessage</a><br />HTTP request message.</dd><dt>pageName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Name of page to render.</dd><dt>isPost</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />`true`if *request* is HTTP post; otherwise, `false`.</dd><dt>cancellationToken</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">System.Threading.CancellationToken</a><br />Propagates notification from client that operations should be canceled.</dd><dt>model (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />Reference to model to use when rendering Razor templates, if any.</dd><dt>modelType (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">System.Type</a><br />Type of *model*, if any.</dd><dt>database (Optional)</dt><dd>Type: <a href="T_GSF_Data_AdoDataConnection">GSF.Data.AdoDataConnection</a><br /><a href="T_GSF_Data_AdoDataConnection">AdoDataConnection</a> to use, if any.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/dd321424" target="_blank">Task</a>(<a href="http://msdn2.microsoft.com/en-us/library/hh159046" target="_blank">HttpResponseMessage</a>)<br />HTTP response for provided request.

## See Also


#### Reference
<a href="T_GSF_Web_Hosting_WebServer">WebServer Class</a><br /><a href="N_GSF_Web_Hosting">GSF.Web.Hosting Namespace</a><br />