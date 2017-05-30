# ClientHelper.OnReceivedServiceUpdate Method 
 

Raises the <a href="E_GSF_ServiceProcess_ClientHelper_ReceivedServiceUpdate">ReceivedServiceUpdate</a> event.

**Namespace:**&nbsp;<a href="N_GSF_ServiceProcess">GSF.ServiceProcess</a><br />**Assembly:**&nbsp;GSF.ServiceProcess (in GSF.ServiceProcess.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual void OnReceivedServiceUpdate(
	<a href="T_GSF_UpdateType">UpdateType</a> type,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> update
)
```

**VB**<br />
``` VB
Protected Overridable Sub OnReceivedServiceUpdate ( 
	type As <a href="T_GSF_UpdateType">UpdateType</a>,
	update As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
)
```

**C++**<br />
``` C++
protected:
virtual void OnReceivedServiceUpdate(
	<a href="T_GSF_UpdateType">UpdateType</a> type, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ update
)
```

**F#**<br />
``` F#
abstract OnReceivedServiceUpdate : 
        type : <a href="T_GSF_UpdateType">UpdateType</a> * 
        update : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> unit 
override OnReceivedServiceUpdate : 
        type : <a href="T_GSF_UpdateType">UpdateType</a> * 
        update : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> unit 
```

**JavaScript**<br />
``` JavaScript
function OnReceivedServiceUpdate(type, update);
```


#### Parameters
&nbsp;<dl><dt>type</dt><dd>Type: <a href="T_GSF_UpdateType">GSF.UpdateType</a><br />One of the <a href="T_GSF_UpdateType">UpdateType</a> values.</dd><dt>update</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Update message received.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_ServiceProcess_ClientHelper">ClientHelper Class</a><br /><a href="N_GSF_ServiceProcess">GSF.ServiceProcess Namespace</a><br />