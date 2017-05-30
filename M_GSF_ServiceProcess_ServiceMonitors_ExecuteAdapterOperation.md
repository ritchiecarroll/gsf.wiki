# ServiceMonitors.ExecuteAdapterOperation Method 
 

Executes an operation on the *adapter* with the given *data*.

**Namespace:**&nbsp;<a href="N_GSF_ServiceProcess">GSF.ServiceProcess</a><br />**Assembly:**&nbsp;GSF.ServiceProcess (in GSF.ServiceProcess.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected override void ExecuteAdapterOperation(
	<a href="T_GSF_ServiceProcess_IServiceMonitor">IServiceMonitor</a> adapter,
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> data
)
```

**VB**<br />
``` VB
Protected Overrides Sub ExecuteAdapterOperation ( 
	adapter As <a href="T_GSF_ServiceProcess_IServiceMonitor">IServiceMonitor</a>,
	data As <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>
)
```

**C++**<br />
``` C++
protected:
virtual void ExecuteAdapterOperation(
	<a href="T_GSF_ServiceProcess_IServiceMonitor">IServiceMonitor</a>^ adapter, 
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^ data
) override
```

**F#**<br />
``` F#
abstract ExecuteAdapterOperation : 
        adapter : <a href="T_GSF_ServiceProcess_IServiceMonitor">IServiceMonitor</a> * 
        data : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> -> unit 
override ExecuteAdapterOperation : 
        adapter : <a href="T_GSF_ServiceProcess_IServiceMonitor">IServiceMonitor</a> * 
        data : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> -> unit 
```

**JavaScript**<br />
``` JavaScript
function ExecuteAdapterOperation(adapter, data);
```


#### Parameters
&nbsp;<dl><dt>adapter</dt><dd>Type: <a href="T_GSF_ServiceProcess_IServiceMonitor">GSF.ServiceProcess.IServiceMonitor</a><br />Adapter on which an operation is to be executed.</dd><dt>data</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />The operation to be executed.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_ServiceProcess_ServiceMonitors">ServiceMonitors Class</a><br /><a href="N_GSF_ServiceProcess">GSF.ServiceProcess Namespace</a><br />