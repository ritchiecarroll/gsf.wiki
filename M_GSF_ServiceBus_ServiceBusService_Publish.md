# ServiceBusService.Publish Method 
 

Sends the *message* to the <a href="T_GSF_ServiceBus_ServiceBusService">ServiceBusService</a> for distribution amongst its registered consumers.

**Namespace:**&nbsp;<a href="N_GSF_ServiceBus">GSF.ServiceBus</a><br />**Assembly:**&nbsp;GSF.ServiceBus (in GSF.ServiceBus.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual void Publish(
	<a href="T_GSF_ServiceBus_Message">Message</a> message
)
```

**VB**<br />
``` VB
Public Overridable Sub Publish ( 
	message As <a href="T_GSF_ServiceBus_Message">Message</a>
)
```

**C++**<br />
``` C++
public:
virtual void Publish(
	<a href="T_GSF_ServiceBus_Message">Message</a>^ message
)
```

**F#**<br />
``` F#
abstract Publish : 
        message : <a href="T_GSF_ServiceBus_Message">Message</a> -> unit 
override Publish : 
        message : <a href="T_GSF_ServiceBus_Message">Message</a> -> unit 
```

**JavaScript**<br />
``` JavaScript
function Publish(message);
```


#### Parameters
&nbsp;<dl><dt>message</dt><dd>Type: <a href="T_GSF_ServiceBus_Message">GSF.ServiceBus.Message</a><br />The <a href="T_GSF_ServiceBus_Message">Message</a> that is to be distributed.</dd></dl>

#### Implements
<a href="M_GSF_ServiceBus_IServiceBusService_Publish">IServiceBusService.Publish(Message)</a><br />

## See Also


#### Reference
<a href="T_GSF_ServiceBus_ServiceBusService">ServiceBusService Class</a><br /><a href="N_GSF_ServiceBus">GSF.ServiceBus Namespace</a><br />