# ServiceBusService.GetLatestMessage Method 
 

Gets the latest <a href="T_GSF_ServiceBus_Message">Message</a> distributed to the subscribers of the specified *topic*.

**Namespace:**&nbsp;<a href="N_GSF_ServiceBus">GSF.ServiceBus</a><br />**Assembly:**&nbsp;GSF.ServiceBus (in GSF.ServiceBus.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual <a href="T_GSF_ServiceBus_Message">Message</a> GetLatestMessage(
	<a href="T_GSF_ServiceBus_RegistrationRequest">RegistrationRequest</a> topic
)
```

**VB**<br />
``` VB
Public Overridable Function GetLatestMessage ( 
	topic As <a href="T_GSF_ServiceBus_RegistrationRequest">RegistrationRequest</a>
) As <a href="T_GSF_ServiceBus_Message">Message</a>
```

**C++**<br />
``` C++
public:
virtual <a href="T_GSF_ServiceBus_Message">Message</a>^ GetLatestMessage(
	<a href="T_GSF_ServiceBus_RegistrationRequest">RegistrationRequest</a>^ topic
)
```

**F#**<br />
``` F#
abstract GetLatestMessage : 
        topic : <a href="T_GSF_ServiceBus_RegistrationRequest">RegistrationRequest</a> -> <a href="T_GSF_ServiceBus_Message">Message</a> 
override GetLatestMessage : 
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

#### Implements
<a href="M_GSF_ServiceBus_IServiceBusService_GetLatestMessage">IServiceBusService.GetLatestMessage(RegistrationRequest)</a><br />

## See Also


#### Reference
<a href="T_GSF_ServiceBus_ServiceBusService">ServiceBusService Class</a><br /><a href="N_GSF_ServiceBus">GSF.ServiceBus Namespace</a><br />