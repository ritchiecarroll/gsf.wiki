# IServiceBusService.Unregister Method 
 

Unregisters a previous registration with the <a href="T_GSF_ServiceBus_ServiceBusService">ServiceBusService</a> to produce or consume <a href="T_GSF_ServiceBus_Message">Message</a>s

**Namespace:**&nbsp;<a href="N_GSF_ServiceBus">GSF.ServiceBus</a><br />**Assembly:**&nbsp;GSF.ServiceBus (in GSF.ServiceBus.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/ms576472" target="_blank">OperationContractAttribute</a>]
void Unregister(
	<a href="T_GSF_ServiceBus_RegistrationRequest">RegistrationRequest</a> request
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/ms576472" target="_blank">OperationContractAttribute</a>>
Sub Unregister ( 
	request As <a href="T_GSF_ServiceBus_RegistrationRequest">RegistrationRequest</a>
)
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/ms576472" target="_blank">OperationContractAttribute</a>]
void Unregister(
	<a href="T_GSF_ServiceBus_RegistrationRequest">RegistrationRequest</a>^ request
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/ms576472" target="_blank">OperationContractAttribute</a>>]
abstract Unregister : 
        request : <a href="T_GSF_ServiceBus_RegistrationRequest">RegistrationRequest</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
function Unregister(request);
```


#### Parameters
&nbsp;<dl><dt>request</dt><dd>Type: <a href="T_GSF_ServiceBus_RegistrationRequest">GSF.ServiceBus.RegistrationRequest</a><br />The <a href="T_GSF_ServiceBus_RegistrationRequest">RegistrationRequest</a> used when registering.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_ServiceBus_IServiceBusService">IServiceBusService Interface</a><br /><a href="N_GSF_ServiceBus">GSF.ServiceBus Namespace</a><br />