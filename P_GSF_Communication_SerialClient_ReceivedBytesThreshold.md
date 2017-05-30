# SerialClient.ReceivedBytesThreshold Property 
 

Gets or sets the needed number of bytes in the internal input buffer before a <a href="M_GSF_Communication_ClientBase_OnReceiveDataComplete">OnReceiveDataComplete(Byte[], Int32)</a> event occurs.

**Namespace:**&nbsp;<a href="N_GSF_Communication">GSF.Communication</a><br />**Assembly:**&nbsp;GSF.Communication (in GSF.Communication.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> ReceivedBytesThreshold { get; set; }
```

**VB**<br />
``` VB
Public Property ReceivedBytesThreshold As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
property <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> ReceivedBytesThreshold {
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> value);
}
```

**F#**<br />
``` F#
member ReceivedBytesThreshold : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_ReceivedBytesThreshold();
function set_ReceivedBytesThreshold(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>

## Remarks
This option is ignored under Mono deployments.

## See Also


#### Reference
<a href="T_GSF_Communication_SerialClient">SerialClient Class</a><br /><a href="N_GSF_Communication">GSF.Communication Namespace</a><br />