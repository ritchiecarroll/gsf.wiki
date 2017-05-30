# IServiceBusService.Publish Method 
 

Sends the *message* to the <a href="T_GSF_ServiceBus_ServiceBusService">ServiceBusService</a> for distribution amongst its registered consumers.

**Namespace:**&nbsp;<a href="N_GSF_ServiceBus">GSF.ServiceBus</a><br />**Assembly:**&nbsp;GSF.ServiceBus (in GSF.ServiceBus.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/ms576472" target="_blank">OperationContractAttribute</a>]
void Publish(
	<a href="T_GSF_ServiceBus_Message">Message</a> message
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/ms576472" target="_blank">OperationContractAttribute</a>>
Sub Publish ( 
	message As <a href="T_GSF_ServiceBus_Message">Message</a>
)
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/ms576472" target="_blank">OperationContractAttribute</a>]
void Publish(
	<a href="T_GSF_ServiceBus_Message">Message</a>^ message
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/ms576472" target="_blank">OperationContractAttribute</a>>]
abstract Publish : 
        message : <a href="T_GSF_ServiceBus_Message">Message</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
function Publish(message);
```


#### Parameters
&nbsp;<dl><dt>message</dt><dd>Type: <a href="T_GSF_ServiceBus_Message">GSF.ServiceBus.Message</a><br />The <a href="T_GSF_ServiceBus_Message">Message</a> that is to be distributed.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_ServiceBus_IServiceBusService">IServiceBusService Interface</a><br /><a href="N_GSF_ServiceBus">GSF.ServiceBus Namespace</a><br />