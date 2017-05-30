# IServiceBusService.GetClients Method 
 

Gets a list of all clients connected to the <a href="T_GSF_ServiceBus_ServiceBusService">ServiceBusService</a>.

**Namespace:**&nbsp;<a href="N_GSF_ServiceBus">GSF.ServiceBus</a><br />**Assembly:**&nbsp;GSF.ServiceBus (in GSF.ServiceBus.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/ms576472" target="_blank">OperationContractAttribute</a>]
<a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection</a><<a href="T_GSF_ServiceBus_ClientInfo">ClientInfo</a>> GetClients()
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/ms576472" target="_blank">OperationContractAttribute</a>>
Function GetClients As <a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection</a>(Of <a href="T_GSF_ServiceBus_ClientInfo">ClientInfo</a>)
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/ms576472" target="_blank">OperationContractAttribute</a>]
<a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection</a><<a href="T_GSF_ServiceBus_ClientInfo">ClientInfo</a>^>^ GetClients()
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/ms576472" target="_blank">OperationContractAttribute</a>>]
abstract GetClients : unit -> <a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection</a><<a href="T_GSF_ServiceBus_ClientInfo">ClientInfo</a>> 

```

**JavaScript**<br />
``` JavaScript
function GetClients();
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection</a>(<a href="T_GSF_ServiceBus_ClientInfo">ClientInfo</a>)<br />An <a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection(T)</a> of <a href="T_GSF_ServiceBus_ClientInfo">ClientInfo</a> objects.

## See Also


#### Reference
<a href="T_GSF_ServiceBus_IServiceBusService">IServiceBusService Interface</a><br /><a href="N_GSF_ServiceBus">GSF.ServiceBus Namespace</a><br />