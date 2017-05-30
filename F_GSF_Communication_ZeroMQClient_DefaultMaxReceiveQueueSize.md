# ZeroMQClient.DefaultMaxReceiveQueueSize Field
 

Specifies the default value for the <a href="P_GSF_Communication_ZeroMQClient_MaxReceiveQueueSize">MaxReceiveQueueSize</a> property.

**Namespace:**&nbsp;<a href="N_GSF_Communication">GSF.Communication</a><br />**Assembly:**&nbsp;GSF.Communication (in GSF.Communication.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public const <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> DefaultMaxReceiveQueueSize = 500000
```

**VB**<br />
``` VB
Public Const DefaultMaxReceiveQueueSize As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a> = 500000
```

**C++**<br />
``` C++
public:
literal <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> DefaultMaxReceiveQueueSize = 500000
```

**F#**<br />
``` F#
static val mutable DefaultMaxReceiveQueueSize: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>
```

**JavaScript**<br />
``` JavaScript
var GSF.Communication.ZeroMQClient.DefaultMaxReceiveQueueSize
```


#### Field Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>

## Remarks
Maps to ZeroMQ high water mark setting for inbound messages.

## See Also


#### Reference
<a href="T_GSF_Communication_ZeroMQClient">ZeroMQClient Class</a><br /><a href="N_GSF_Communication">GSF.Communication Namespace</a><br />