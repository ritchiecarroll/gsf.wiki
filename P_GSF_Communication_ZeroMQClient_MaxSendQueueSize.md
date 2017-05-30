# ZeroMQClient.MaxSendQueueSize Property 
 

Gets or sets the maximum size for the send queue before payloads are dumped from the queue.

**Namespace:**&nbsp;<a href="N_GSF_Communication">GSF.Communication</a><br />**Assembly:**&nbsp;GSF.Communication (in GSF.Communication.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>(500000)]
public <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> MaxSendQueueSize { get; set; }
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>(500000)>
Public Property MaxSendQueueSize As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>(500000)]
property <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> MaxSendQueueSize {
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> value);
}
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>(500000)>]
member MaxSendQueueSize : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_MaxSendQueueSize();
function set_MaxSendQueueSize(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>

## Remarks
Maps to ZeroMQ high water mark setting for outbound messages.

## See Also


#### Reference
<a href="T_GSF_Communication_ZeroMQClient">ZeroMQClient Class</a><br /><a href="N_GSF_Communication">GSF.Communication Namespace</a><br />