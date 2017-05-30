# ServiceBusService.BufferThreshold Property 
 

Gets or sets the maximum number of <a href="T_GSF_ServiceBus_Message">Message</a>s that can be buffered for distribution by the <a href="T_GSF_ServiceBus_ServiceBusService">ServiceBusService</a> before the the oldest buffered <a href="T_GSF_ServiceBus_Message">Message</a>s are discarded to keep memory consumption in check by avoiding <a href="T_GSF_ServiceBus_Message">Message</a> flooding.

**Namespace:**&nbsp;<a href="N_GSF_ServiceBus">GSF.ServiceBus</a><br />**Assembly:**&nbsp;GSF.ServiceBus (in GSF.ServiceBus.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> BufferThreshold { get; set; }
```

**VB**<br />
``` VB
Public Property BufferThreshold As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
property <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> BufferThreshold {
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> value);
}
```

**F#**<br />
``` F#
member BufferThreshold : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_BufferThreshold();
function set_BufferThreshold(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>

## Remarks
Set BufferThreshold to -1 to disable discarding of <a href="T_GSF_ServiceBus_Message">Message</a>s.

## See Also


#### Reference
<a href="T_GSF_ServiceBus_ServiceBusService">ServiceBusService Class</a><br /><a href="N_GSF_ServiceBus">GSF.ServiceBus Namespace</a><br />