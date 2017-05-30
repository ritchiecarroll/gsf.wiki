# RazorEngine(*TLanguage*).PreCompile Method 
 

Kicks off a task to pre-compile Razor templates.

**Namespace:**&nbsp;<a href="N_GSF_Web_Model">GSF.Web.Model</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/dd235678" target="_blank">Task</a> PreCompile(
	<a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>> exceptionHandler = null
)
```

**VB**<br />
``` VB
Public Function PreCompile ( 
	Optional exceptionHandler As <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>) = Nothing
) As <a href="http://msdn2.microsoft.com/en-us/library/dd235678" target="_blank">Task</a>
```

**C++**<br />
``` C++
public:
virtual <a href="http://msdn2.microsoft.com/en-us/library/dd235678" target="_blank">Task</a>^ PreCompile(
	<a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>^>^ exceptionHandler = nullptr
) sealed
```

**F#**<br />
``` F#
abstract PreCompile : 
        ?exceptionHandler : <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>> 
(* Defaults:
        let _exceptionHandler = defaultArg exceptionHandler null
*)
-> <a href="http://msdn2.microsoft.com/en-us/library/dd235678" target="_blank">Task</a> 
override PreCompile : 
        ?exceptionHandler : <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>> 
(* Defaults:
        let _exceptionHandler = defaultArg exceptionHandler null
*)
-> <a href="http://msdn2.microsoft.com/en-us/library/dd235678" target="_blank">Task</a> 
```

**JavaScript**<br />
``` JavaScript
function PreCompile(exceptionHandler);
```


#### Parameters
&nbsp;<dl><dt>exceptionHandler (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">System.Action</a>(<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>)<br />Exception handler used to report issues, if any.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/dd235678" target="_blank">Task</a><br />\[Missing <returns> documentation for "M:GSF.Web.Model.RazorEngine`1.PreCompile(System.Action{System.Exception})"\]

#### Implements
<a href="M_GSF_Web_Model_IRazorEngine_PreCompile">IRazorEngine.PreCompile(Action(Exception))</a><br />

## See Also


#### Reference
<a href="T_GSF_Web_Model_RazorEngine_1">RazorEngine(TLanguage) Class</a><br /><a href="N_GSF_Web_Model">GSF.Web.Model Namespace</a><br />