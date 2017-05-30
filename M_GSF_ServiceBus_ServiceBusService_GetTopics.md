# ServiceBusService.GetTopics Method 
 

Gets a list of all <a href="T_GSF_ServiceBus_MessageType">Topic</a>s registered on the <a href="T_GSF_ServiceBus_ServiceBusService">ServiceBusService</a>.

**Namespace:**&nbsp;<a href="N_GSF_ServiceBus">GSF.ServiceBus</a><br />**Assembly:**&nbsp;GSF.ServiceBus (in GSF.ServiceBus.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual <a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection</a><<a href="T_GSF_ServiceBus_RegistrationInfo">RegistrationInfo</a>> GetTopics()
```

**VB**<br />
``` VB
Public Overridable Function GetTopics As <a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection</a>(Of <a href="T_GSF_ServiceBus_RegistrationInfo">RegistrationInfo</a>)
```

**C++**<br />
``` C++
public:
virtual <a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection</a><<a href="T_GSF_ServiceBus_RegistrationInfo">RegistrationInfo</a>^>^ GetTopics()
```

**F#**<br />
``` F#
abstract GetTopics : unit -> <a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection</a><<a href="T_GSF_ServiceBus_RegistrationInfo">RegistrationInfo</a>> 
override GetTopics : unit -> <a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection</a><<a href="T_GSF_ServiceBus_RegistrationInfo">RegistrationInfo</a>> 
```

**JavaScript**<br />
``` JavaScript
function GetTopics();
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection</a>(<a href="T_GSF_ServiceBus_RegistrationInfo">RegistrationInfo</a>)<br />An <a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection(T)</a> of <a href="T_GSF_ServiceBus_RegistrationInfo">RegistrationInfo</a> objects.

#### Implements
<a href="M_GSF_ServiceBus_IServiceBusService_GetTopics">IServiceBusService.GetTopics()</a><br />

## See Also


#### Reference
<a href="T_GSF_ServiceBus_ServiceBusService">ServiceBusService Class</a><br /><a href="N_GSF_ServiceBus">GSF.ServiceBus Namespace</a><br />