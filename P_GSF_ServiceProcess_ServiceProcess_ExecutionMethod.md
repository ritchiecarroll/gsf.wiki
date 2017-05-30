# ServiceProcess.ExecutionMethod Property 
 

Gets or sets the <a href="http://msdn2.microsoft.com/en-us/library/y22acf51" target="_blank">Delegate</a> that gets invoked when <a href="M_GSF_ServiceProcess_ServiceProcess_Start">Start()</a> is called.

**Namespace:**&nbsp;<a href="N_GSF_ServiceProcess">GSF.ServiceProcess</a><br />**Assembly:**&nbsp;GSF.ServiceProcess (in GSF.ServiceProcess.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/bb549311" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>, <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>[]> ExecutionMethod { get; set; }
```

**VB**<br />
``` VB
Public Property ExecutionMethod As <a href="http://msdn2.microsoft.com/en-us/library/bb549311" target="_blank">Action</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>, <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>())
	Get
	Set
```

**C++**<br />
``` C++
public:
property <a href="http://msdn2.microsoft.com/en-us/library/bb549311" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^, array<<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^>^>^ ExecutionMethod {
	<a href="http://msdn2.microsoft.com/en-us/library/bb549311" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^, array<<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^>^>^ get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/bb549311" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^, array<<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^>^>^ value);
}
```

**F#**<br />
``` F#
member ExecutionMethod : <a href="http://msdn2.microsoft.com/en-us/library/bb549311" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>, <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>[]> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_ExecutionMethod();
function set_ExecutionMethod(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549311" target="_blank">Action</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>, <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>[])

## Remarks
Argument1 gets the <a href="P_GSF_ServiceProcess_ServiceProcess_Name">Name</a> of the <a href="T_GSF_ServiceProcess_ServiceProcess">ServiceProcess</a>.<br /> Argument2 gets the <a href="P_GSF_ServiceProcess_ServiceProcess_Arguments">Arguments</a> of the <a href="T_GSF_ServiceProcess_ServiceProcess">ServiceProcess</a>.

## See Also


#### Reference
<a href="T_GSF_ServiceProcess_ServiceProcess">ServiceProcess Class</a><br /><a href="N_GSF_ServiceProcess">GSF.ServiceProcess Namespace</a><br />