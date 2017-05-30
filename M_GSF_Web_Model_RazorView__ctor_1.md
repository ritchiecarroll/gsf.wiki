# RazorView Constructor (IRazorEngine, String, Object, Type, Type, Type, AdoDataConnection, Action(Exception))
 

Creates a new <a href="T_GSF_Web_Model_RazorView">RazorView</a>.

**Namespace:**&nbsp;<a href="N_GSF_Web_Model">GSF.Web.Model</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public RazorView(
	<a href="T_GSF_Web_Model_IRazorEngine">IRazorEngine</a> razorEngine,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> templateName,
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> model = null,
	<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> modelType = null,
	<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> pagedViewModelDataType = null,
	<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> pagedViewModelHubType = null,
	<a href="T_GSF_Data_AdoDataConnection">AdoDataConnection</a> database = null,
	<a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>> exceptionHandler = null
)
```

**VB**<br />
``` VB
Public Sub New ( 
	razorEngine As <a href="T_GSF_Web_Model_IRazorEngine">IRazorEngine</a>,
	templateName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	Optional model As <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> = Nothing,
	Optional modelType As <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> = Nothing,
	Optional pagedViewModelDataType As <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> = Nothing,
	Optional pagedViewModelHubType As <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> = Nothing,
	Optional database As <a href="T_GSF_Data_AdoDataConnection">AdoDataConnection</a> = Nothing,
	Optional exceptionHandler As <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>) = Nothing
)
```

**C++**<br />
``` C++
public:
RazorView(
	<a href="T_GSF_Web_Model_IRazorEngine">IRazorEngine</a>^ razorEngine, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ templateName, 
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^ model = nullptr, 
	<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>^ modelType = nullptr, 
	<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>^ pagedViewModelDataType = nullptr, 
	<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>^ pagedViewModelHubType = nullptr, 
	<a href="T_GSF_Data_AdoDataConnection">AdoDataConnection</a>^ database = nullptr, 
	<a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>^>^ exceptionHandler = nullptr
)
```

**F#**<br />
``` F#
new : 
        razorEngine : <a href="T_GSF_Web_Model_IRazorEngine">IRazorEngine</a> * 
        templateName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ?model : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> * 
        ?modelType : <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> * 
        ?pagedViewModelDataType : <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> * 
        ?pagedViewModelHubType : <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> * 
        ?database : <a href="T_GSF_Data_AdoDataConnection">AdoDataConnection</a> * 
        ?exceptionHandler : <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>> 
(* Defaults:
        let _model = defaultArg model null
        let _modelType = defaultArg modelType null
        let _pagedViewModelDataType = defaultArg pagedViewModelDataType null
        let _pagedViewModelHubType = defaultArg pagedViewModelHubType null
        let _database = defaultArg database null
        let _exceptionHandler = defaultArg exceptionHandler null
*)
-> RazorView
```

**JavaScript**<br />
``` JavaScript
GSF.Web.Model.RazorView = function(razorEngine, templateName, model, modelType, pagedViewModelDataType, pagedViewModelHubType, database, exceptionHandler);
```


#### Parameters
&nbsp;<dl><dt>razorEngine</dt><dd>Type: <a href="T_GSF_Web_Model_IRazorEngine">GSF.Web.Model.IRazorEngine</a><br /><a href="T_GSF_Web_Model_IRazorEngine">IRazorEngine</a> instance to use.</dd><dt>templateName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Name of template file, typically a .cshtml or .vbhtml file.</dd><dt>model (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />Reference to model to use when rendering template.</dd><dt>modelType (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">System.Type</a><br />Type of *model*.</dd><dt>pagedViewModelDataType (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">System.Type</a><br />Type of data class for views based on paged view model, if any.</dd><dt>pagedViewModelHubType (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">System.Type</a><br />Type of SignalR hub for views based on paged view model, if any.</dd><dt>database (Optional)</dt><dd>Type: <a href="T_GSF_Data_AdoDataConnection">GSF.Data.AdoDataConnection</a><br /><a href="T_GSF_Data_AdoDataConnection">AdoDataConnection</a> to use, if any.</dd><dt>exceptionHandler (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">System.Action</a>(<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>)<br />Delegate to handle exceptions, if any.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Web_Model_RazorView">RazorView Class</a><br /><a href="Overload_GSF_Web_Model_RazorView__ctor">RazorView Overload</a><br /><a href="N_GSF_Web_Model">GSF.Web.Model Namespace</a><br />