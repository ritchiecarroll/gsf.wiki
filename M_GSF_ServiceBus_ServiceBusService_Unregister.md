# ServiceBusService.Unregister Method 
 

Unregisters a previous registration with the <a href="T_GSF_ServiceBus_ServiceBusService">ServiceBusService</a> to produce or consume <a href="T_GSF_ServiceBus_Message">Message</a>s

**Namespace:**&nbsp;<a href="N_GSF_ServiceBus">GSF.ServiceBus</a><br />**Assembly:**&nbsp;GSF.ServiceBus (in GSF.ServiceBus.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual void Unregister(
	<a href="T_GSF_ServiceBus_RegistrationRequest">RegistrationRequest</a> request
)
```

**VB**<br />
``` VB
Public Overridable Sub Unregister ( 
	request As <a href="T_GSF_ServiceBus_RegistrationRequest">RegistrationRequest</a>
)
```

**C++**<br />
``` C++
public:
virtual void Unregister(
	<a href="T_GSF_ServiceBus_RegistrationRequest">RegistrationRequest</a>^ request
)
```

**F#**<br />
``` F#
abstract Unregister : 
        request : <a href="T_GSF_ServiceBus_RegistrationRequest">RegistrationRequest</a> -> unit 
override Unregister : 
        request : <a href="T_GSF_ServiceBus_RegistrationRequest">RegistrationRequest</a> -> unit 
```

**JavaScript**<br />
``` JavaScript
function Unregister(request);
```


#### Parameters
&nbsp;<dl><dt>request</dt><dd>Type: <a href="T_GSF_ServiceBus_RegistrationRequest">GSF.ServiceBus.RegistrationRequest</a><br />The <a href="T_GSF_ServiceBus_RegistrationRequest">RegistrationRequest</a> used when registering.</dd></dl>

#### Implements
<a href="M_GSF_ServiceBus_IServiceBusService_Unregister">IServiceBusService.Unregister(RegistrationRequest)</a><br />

## See Also


#### Reference
<a href="T_GSF_ServiceBus_ServiceBusService">ServiceBusService Class</a><br /><a href="N_GSF_ServiceBus">GSF.ServiceBus Namespace</a><br />