# IServiceBusService.GetLatestMessage Method 
 

Gets the latest <a href="T_GSF_ServiceBus_Message">Message</a> distributed to the subscribers of the specified *topic*.

**Namespace:**&nbsp;<a href="N_GSF_ServiceBus">GSF.ServiceBus</a><br />**Assembly:**&nbsp;GSF.ServiceBus (in GSF.ServiceBus.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/ms576472" target="_blank">OperationContractAttribute</a>]
<a href="T_GSF_ServiceBus_Message">Message</a> GetLatestMessage(
	<a href="T_GSF_ServiceBus_RegistrationRequest">RegistrationRequest</a> topic
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/ms576472" target="_blank">OperationContractAttribute</a>>
Function GetLatestMessage ( 
	topic As <a href="T_GSF_ServiceBus_RegistrationRequest">RegistrationRequest</a>
) As <a href="T_GSF_ServiceBus_Message">Message</a>
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/ms576472" target="_blank">OperationContractAttribute</a>]
<a href="T_GSF_ServiceBus_Message">Message</a>^ GetLatestMessage(
	<a href="T_GSF_ServiceBus_RegistrationRequest">RegistrationRequest</a>^ topic
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/ms576472" target="_blank">OperationContractAttribute</a>>]
abstract GetLatestMessage : 
        topic : <a href="T_GSF_ServiceBus_RegistrationRequest">RegistrationRequest</a> -> <a href="T_GSF_ServiceBus_Message">Message</a> 

```

**JavaScript**<br />
``` JavaScript
function GetLatestMessage(topic);
```


#### Parameters
&nbsp;<dl><dt>topic</dt><dd>Type: <a href="T_GSF_ServiceBus_RegistrationRequest">GSF.ServiceBus.RegistrationRequest</a><br />The topic <a href="T_GSF_ServiceBus_RegistrationRequest">RegistrationRequest</a> used when registering.</dd></dl>

#### Return Value
Type: <a href="T_GSF_ServiceBus_Message">Message</a><br />The latest <a href="T_GSF_ServiceBus_Message">Message</a> distributed to the *topic* subscribers.

## See Also


#### Reference
<a href="T_GSF_ServiceBus_IServiceBusService">IServiceBusService Interface</a><br /><a href="N_GSF_ServiceBus">GSF.ServiceBus Namespace</a><br />