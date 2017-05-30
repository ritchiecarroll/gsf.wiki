# RecordOperationsHub(*T*) Constructor (String, Action(String, UpdateType), Action(Exception))
 

Creates a new <a href="T_GSF_Web_Hubs_RecordOperationsHub_1">RecordOperationsHub(T)</a> with the specified <a href="P_GSF_Web_Hubs_RecordOperationsHub_1_DataContext">DataContext</a> and logging functions.

**Namespace:**&nbsp;<a href="N_GSF_Web_Hubs">GSF.Web.Hubs</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected RecordOperationsHub(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> settingsCategory,
	<a href="http://msdn2.microsoft.com/en-us/library/bb549311" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>, <a href="T_GSF_UpdateType">UpdateType</a>> logStatusMessageFunction,
	<a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>> logExceptionFunction
)
```

**VB**<br />
``` VB
Protected Sub New ( 
	settingsCategory As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	logStatusMessageFunction As <a href="http://msdn2.microsoft.com/en-us/library/bb549311" target="_blank">Action</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>, <a href="T_GSF_UpdateType">UpdateType</a>),
	logExceptionFunction As <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>)
)
```

**C++**<br />
``` C++
protected:
RecordOperationsHub(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ settingsCategory, 
	<a href="http://msdn2.microsoft.com/en-us/library/bb549311" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^, <a href="T_GSF_UpdateType">UpdateType</a>>^ logStatusMessageFunction, 
	<a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>^>^ logExceptionFunction
)
```

**F#**<br />
``` F#
new : 
        settingsCategory : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        logStatusMessageFunction : <a href="http://msdn2.microsoft.com/en-us/library/bb549311" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>, <a href="T_GSF_UpdateType">UpdateType</a>> * 
        logExceptionFunction : <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>> -> RecordOperationsHub
```

**JavaScript**<br />
``` JavaScript
GSF.Web.Hubs.RecordOperationsHub = function(settingsCategory, logStatusMessageFunction, logExceptionFunction);
```


#### Parameters
&nbsp;<dl><dt>settingsCategory</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Setting category that contains the connection settings.</dd><dt>logStatusMessageFunction</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549311" target="_blank">System.Action</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>, <a href="T_GSF_UpdateType">UpdateType</a>)<br />Delegate to use to log status messages, if any.</dd><dt>logExceptionFunction</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">System.Action</a>(<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>)<br />Delegate to use to log exceptions, if any.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Web_Hubs_RecordOperationsHub_1">RecordOperationsHub(T) Class</a><br /><a href="Overload_GSF_Web_Hubs_RecordOperationsHub_1__ctor">RecordOperationsHub(T) Overload</a><br /><a href="N_GSF_Web_Hubs">GSF.Web.Hubs Namespace</a><br />