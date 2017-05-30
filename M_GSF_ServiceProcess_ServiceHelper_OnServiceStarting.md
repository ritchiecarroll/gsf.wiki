# ServiceHelper.OnServiceStarting Method 
 

Raises the <a href="E_GSF_ServiceProcess_ServiceHelper_ServiceStarting">ServiceStarting</a> event.

**Namespace:**&nbsp;<a href="N_GSF_ServiceProcess">GSF.ServiceProcess</a><br />**Assembly:**&nbsp;GSF.ServiceProcess (in GSF.ServiceProcess.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual void OnServiceStarting(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>[] args
)
```

**VB**<br />
``` VB
Protected Overridable Sub OnServiceStarting ( 
	args As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>()
)
```

**C++**<br />
``` C++
protected:
virtual void OnServiceStarting(
	array<<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^>^ args
)
```

**F#**<br />
``` F#
abstract OnServiceStarting : 
        args : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>[] -> unit 
override OnServiceStarting : 
        args : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>[] -> unit 
```

**JavaScript**<br />
``` JavaScript
function OnServiceStarting(args);
```


#### Parameters
&nbsp;<dl><dt>args</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a>[]<br />Arguments to be sent to <a href="E_GSF_ServiceProcess_ServiceHelper_ServiceStarting">ServiceStarting</a> event.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_ServiceProcess_ServiceHelper">ServiceHelper Class</a><br /><a href="N_GSF_ServiceProcess">GSF.ServiceProcess Namespace</a><br />