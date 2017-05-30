# IServiceBusServiceCallback Interface
 

Defines a callback contract that must be implemented by clients of <a href="T_GSF_ServiceBus_ServiceBusService">ServiceBusService</a> for receiving <a href="T_GSF_ServiceBus_Message">Message</a>s.

**Namespace:**&nbsp;<a href="N_GSF_ServiceBus">GSF.ServiceBus</a><br />**Assembly:**&nbsp;GSF.ServiceBus (in GSF.ServiceBus.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public interface IServiceBusServiceCallback
```

**VB**<br />
``` VB
Public Interface IServiceBusServiceCallback
```

**C++**<br />
``` C++
public interface class IServiceBusServiceCallback
```

**F#**<br />
``` F#
type IServiceBusServiceCallback =  interface end
```

**JavaScript**<br />
``` JavaScript
GSF.ServiceBus.IServiceBusServiceCallback = function();
GSF.ServiceBus.IServiceBusServiceCallback.createInterface('GSF.ServiceBus.IServiceBusServiceCallback');
```

The IServiceBusServiceCallback type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ServiceBus_IServiceBusServiceCallback_ProcessMessage">ProcessMessage</a></td><td>
Invoked when a new <a href="T_GSF_ServiceBus_Message">Message</a> is received from the <a href="T_GSF_ServiceBus_ServiceBusService">ServiceBusService</a>.</td></tr></table>&nbsp;
<a href="#iservicebusservicecallback-interface">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_ServiceBus">GSF.ServiceBus Namespace</a><br />