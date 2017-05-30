# ServiceBusService.Register Method 
 

Registers with the <a href="T_GSF_ServiceBus_ServiceBusService">ServiceBusService</a> to produce or consume <a href="T_GSF_ServiceBus_Message">Message</a>s.

**Namespace:**&nbsp;<a href="N_GSF_ServiceBus">GSF.ServiceBus</a><br />**Assembly:**&nbsp;GSF.ServiceBus (in GSF.ServiceBus.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual void Register(
	<a href="T_GSF_ServiceBus_RegistrationRequest">RegistrationRequest</a> request
)
```

**VB**<br />
``` VB
Public Overridable Sub Register ( 
	request As <a href="T_GSF_ServiceBus_RegistrationRequest">RegistrationRequest</a>
)
```

**C++**<br />
``` C++
public:
virtual void Register(
	<a href="T_GSF_ServiceBus_RegistrationRequest">RegistrationRequest</a>^ request
)
```

**F#**<br />
``` F#
abstract Register : 
        request : <a href="T_GSF_ServiceBus_RegistrationRequest">RegistrationRequest</a> -> unit 
override Register : 
        request : <a href="T_GSF_ServiceBus_RegistrationRequest">RegistrationRequest</a> -> unit 
```

**JavaScript**<br />
``` JavaScript
function Register(request);
```


#### Parameters
&nbsp;<dl><dt>request</dt><dd>Type: <a href="T_GSF_ServiceBus_RegistrationRequest">GSF.ServiceBus.RegistrationRequest</a><br />An <a href="T_GSF_ServiceBus_RegistrationRequest">RegistrationRequest</a> containing registration data.</dd></dl>

#### Implements
<a href="M_GSF_ServiceBus_IServiceBusService_Register">IServiceBusService.Register(RegistrationRequest)</a><br />

## See Also


#### Reference
<a href="T_GSF_ServiceBus_ServiceBusService">ServiceBusService Class</a><br /><a href="N_GSF_ServiceBus">GSF.ServiceBus Namespace</a><br />