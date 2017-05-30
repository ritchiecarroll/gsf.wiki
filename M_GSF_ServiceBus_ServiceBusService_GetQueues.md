# ServiceBusService.GetQueues Method 
 

Gets a list of all <a href="T_GSF_ServiceBus_MessageType">Queue</a>s registered on the <a href="T_GSF_ServiceBus_ServiceBusService">ServiceBusService</a>.

**Namespace:**&nbsp;<a href="N_GSF_ServiceBus">GSF.ServiceBus</a><br />**Assembly:**&nbsp;GSF.ServiceBus (in GSF.ServiceBus.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual <a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection</a><<a href="T_GSF_ServiceBus_RegistrationInfo">RegistrationInfo</a>> GetQueues()
```

**VB**<br />
``` VB
Public Overridable Function GetQueues As <a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection</a>(Of <a href="T_GSF_ServiceBus_RegistrationInfo">RegistrationInfo</a>)
```

**C++**<br />
``` C++
public:
virtual <a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection</a><<a href="T_GSF_ServiceBus_RegistrationInfo">RegistrationInfo</a>^>^ GetQueues()
```

**F#**<br />
``` F#
abstract GetQueues : unit -> <a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection</a><<a href="T_GSF_ServiceBus_RegistrationInfo">RegistrationInfo</a>> 
override GetQueues : unit -> <a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection</a><<a href="T_GSF_ServiceBus_RegistrationInfo">RegistrationInfo</a>> 
```

**JavaScript**<br />
``` JavaScript
function GetQueues();
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection</a>(<a href="T_GSF_ServiceBus_RegistrationInfo">RegistrationInfo</a>)<br />An <a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection(T)</a> of <a href="T_GSF_ServiceBus_RegistrationInfo">RegistrationInfo</a> objects.

#### Implements
<a href="M_GSF_ServiceBus_IServiceBusService_GetQueues">IServiceBusService.GetQueues()</a><br />

## See Also


#### Reference
<a href="T_GSF_ServiceBus_ServiceBusService">ServiceBusService Class</a><br /><a href="N_GSF_ServiceBus">GSF.ServiceBus Namespace</a><br />