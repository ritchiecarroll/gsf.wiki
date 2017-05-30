# DataContext Constructor (String, IRazorEngine, Action(Exception))
 

Creates a new <a href="T_GSF_Web_Model_DataContext">DataContext</a> using the specified *settingsCategory*.

**Namespace:**&nbsp;<a href="N_GSF_Web_Model">GSF.Web.Model</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public DataContext(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> settingsCategory,
	<a href="T_GSF_Web_Model_IRazorEngine">IRazorEngine</a> razorEngine = null,
	<a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>> exceptionHandler = null
)
```

**VB**<br />
``` VB
Public Sub New ( 
	settingsCategory As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	Optional razorEngine As <a href="T_GSF_Web_Model_IRazorEngine">IRazorEngine</a> = Nothing,
	Optional exceptionHandler As <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>) = Nothing
)
```

**C++**<br />
``` C++
public:
DataContext(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ settingsCategory, 
	<a href="T_GSF_Web_Model_IRazorEngine">IRazorEngine</a>^ razorEngine = nullptr, 
	<a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>^>^ exceptionHandler = nullptr
)
```

**F#**<br />
``` F#
new : 
        settingsCategory : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ?razorEngine : <a href="T_GSF_Web_Model_IRazorEngine">IRazorEngine</a> * 
        ?exceptionHandler : <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>> 
(* Defaults:
        let _razorEngine = defaultArg razorEngine null
        let _exceptionHandler = defaultArg exceptionHandler null
*)
-> DataContext
```

**JavaScript**<br />
``` JavaScript
GSF.Web.Model.DataContext = function(settingsCategory, razorEngine, exceptionHandler);
```


#### Parameters
&nbsp;<dl><dt>settingsCategory</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Setting category that contains the connection settings.</dd><dt>razorEngine (Optional)</dt><dd>Type: <a href="T_GSF_Web_Model_IRazorEngine">GSF.Web.Model.IRazorEngine</a><br />Razor engine instance to use for data context; set to `null` to use default embedded resources instance.</dd><dt>exceptionHandler (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">System.Action</a>(<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>)<br />Delegate to handle exceptions.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Web_Model_DataContext">DataContext Class</a><br /><a href="Overload_GSF_Web_Model_DataContext__ctor">DataContext Overload</a><br /><a href="N_GSF_Web_Model">GSF.Web.Model Namespace</a><br />