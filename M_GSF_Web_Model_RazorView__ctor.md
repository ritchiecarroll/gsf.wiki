# RazorView Constructor (IRazorEngine, String, Action(Exception))
 

Creates a new <a href="T_GSF_Web_Model_RazorView">RazorView</a>.

**Namespace:**&nbsp;<a href="N_GSF_Web_Model">GSF.Web.Model</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public RazorView(
	<a href="T_GSF_Web_Model_IRazorEngine">IRazorEngine</a> razorEngine,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> templateName,
	<a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>> exceptionHandler = null
)
```

**VB**<br />
``` VB
Public Sub New ( 
	razorEngine As <a href="T_GSF_Web_Model_IRazorEngine">IRazorEngine</a>,
	templateName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	Optional exceptionHandler As <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>) = Nothing
)
```

**C++**<br />
``` C++
public:
RazorView(
	<a href="T_GSF_Web_Model_IRazorEngine">IRazorEngine</a>^ razorEngine, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ templateName, 
	<a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>^>^ exceptionHandler = nullptr
)
```

**F#**<br />
``` F#
new : 
        razorEngine : <a href="T_GSF_Web_Model_IRazorEngine">IRazorEngine</a> * 
        templateName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ?exceptionHandler : <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>> 
(* Defaults:
        let _exceptionHandler = defaultArg exceptionHandler null
*)
-> RazorView
```

**JavaScript**<br />
``` JavaScript
GSF.Web.Model.RazorView = function(razorEngine, templateName, exceptionHandler);
```


#### Parameters
&nbsp;<dl><dt>razorEngine</dt><dd>Type: <a href="T_GSF_Web_Model_IRazorEngine">GSF.Web.Model.IRazorEngine</a><br /><a href="T_GSF_Web_Model_IRazorEngine">IRazorEngine</a> instance to use.</dd><dt>templateName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Name of template file, typically a .cshtml or .vbhtml file.</dd><dt>exceptionHandler (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">System.Action</a>(<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>)<br />Delegate to handle exceptions, if any.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Web_Model_RazorView">RazorView Class</a><br /><a href="Overload_GSF_Web_Model_RazorView__ctor">RazorView Overload</a><br /><a href="N_GSF_Web_Model">GSF.Web.Model Namespace</a><br />