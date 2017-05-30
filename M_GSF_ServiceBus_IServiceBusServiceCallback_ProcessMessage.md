# IServiceBusServiceCallback.ProcessMessage Method 
 

Invoked when a new <a href="T_GSF_ServiceBus_Message">Message</a> is received from the <a href="T_GSF_ServiceBus_ServiceBusService">ServiceBusService</a>.

**Namespace:**&nbsp;<a href="N_GSF_ServiceBus">GSF.ServiceBus</a><br />**Assembly:**&nbsp;GSF.ServiceBus (in GSF.ServiceBus.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/ms576472" target="_blank">OperationContractAttribute</a>(IsOneWay = true)]
void ProcessMessage(
	<a href="T_GSF_ServiceBus_Message">Message</a> message
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/ms576472" target="_blank">OperationContractAttribute</a>(IsOneWay := true)>
Sub ProcessMessage ( 
	message As <a href="T_GSF_ServiceBus_Message">Message</a>
)
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/ms576472" target="_blank">OperationContractAttribute</a>(IsOneWay = true)]
void ProcessMessage(
	<a href="T_GSF_ServiceBus_Message">Message</a>^ message
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/ms576472" target="_blank">OperationContractAttribute</a>(IsOneWay = true)>]
abstract ProcessMessage : 
        message : <a href="T_GSF_ServiceBus_Message">Message</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
function ProcessMessage(message);
```


#### Parameters
&nbsp;<dl><dt>message</dt><dd>Type: <a href="T_GSF_ServiceBus_Message">GSF.ServiceBus.Message</a><br /><a href="T_GSF_ServiceBus_Message">Message</a> received from the <a href="T_GSF_ServiceBus_ServiceBusService">ServiceBusService</a>.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_ServiceBus_IServiceBusServiceCallback">IServiceBusServiceCallback Interface</a><br /><a href="N_GSF_ServiceBus">GSF.ServiceBus Namespace</a><br />