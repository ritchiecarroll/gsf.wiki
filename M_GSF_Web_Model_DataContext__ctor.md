# DataContext Constructor (AdoDataConnection, Boolean, IRazorEngine, Action(Exception))
 

Creates a new <a href="T_GSF_Web_Model_DataContext">DataContext</a>.

**Namespace:**&nbsp;<a href="N_GSF_Web_Model">GSF.Web.Model</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public DataContext(
	<a href="T_GSF_Data_AdoDataConnection">AdoDataConnection</a> connection = null,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> disposeConnection = false,
	<a href="T_GSF_Web_Model_IRazorEngine">IRazorEngine</a> razorEngine = null,
	<a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>> exceptionHandler = null
)
```

**VB**<br />
``` VB
Public Sub New ( 
	Optional connection As <a href="T_GSF_Data_AdoDataConnection">AdoDataConnection</a> = Nothing,
	Optional disposeConnection As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a> = false,
	Optional razorEngine As <a href="T_GSF_Web_Model_IRazorEngine">IRazorEngine</a> = Nothing,
	Optional exceptionHandler As <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>) = Nothing
)
```

**C++**<br />
``` C++
public:
DataContext(
	<a href="T_GSF_Data_AdoDataConnection">AdoDataConnection</a>^ connection = nullptr, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> disposeConnection = false, 
	<a href="T_GSF_Web_Model_IRazorEngine">IRazorEngine</a>^ razorEngine = nullptr, 
	<a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>^>^ exceptionHandler = nullptr
)
```

**F#**<br />
``` F#
new : 
        ?connection : <a href="T_GSF_Data_AdoDataConnection">AdoDataConnection</a> * 
        ?disposeConnection : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> * 
        ?razorEngine : <a href="T_GSF_Web_Model_IRazorEngine">IRazorEngine</a> * 
        ?exceptionHandler : <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>> 
(* Defaults:
        let _connection = defaultArg connection null
        let _disposeConnection = defaultArg disposeConnection false
        let _razorEngine = defaultArg razorEngine null
        let _exceptionHandler = defaultArg exceptionHandler null
*)
-> DataContext
```

**JavaScript**<br />
``` JavaScript
GSF.Web.Model.DataContext = function(connection, disposeConnection, razorEngine, exceptionHandler);
```


#### Parameters
&nbsp;<dl><dt>connection (Optional)</dt><dd>Type: <a href="T_GSF_Data_AdoDataConnection">GSF.Data.AdoDataConnection</a><br /><a href="T_GSF_Data_AdoDataConnection">AdoDataConnection</a> to use; defaults to a new connection.</dd><dt>disposeConnection (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Set to `true` to dispose the provided *connection*.</dd><dt>razorEngine (Optional)</dt><dd>Type: <a href="T_GSF_Web_Model_IRazorEngine">GSF.Web.Model.IRazorEngine</a><br />Razor engine instance to use for data context; set to `null` to use default embedded resources instance.</dd><dt>exceptionHandler (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">System.Action</a>(<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>)<br />Delegate to handle exceptions.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Web_Model_DataContext">DataContext Class</a><br /><a href="Overload_GSF_Web_Model_DataContext__ctor">DataContext Overload</a><br /><a href="N_GSF_Web_Model">GSF.Web.Model Namespace</a><br />