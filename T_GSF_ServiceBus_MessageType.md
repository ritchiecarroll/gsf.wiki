# MessageType Enumeration
 

Indicates how a <a href="T_GSF_ServiceBus_Message">Message</a> is distributed by the <a href="T_GSF_ServiceBus_ServiceBusService">ServiceBusService</a>.

**Namespace:**&nbsp;<a href="N_GSF_ServiceBus">GSF.ServiceBus</a><br />**Assembly:**&nbsp;GSF.ServiceBus (in GSF.ServiceBus.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public enum MessageType
```

**VB**<br />
``` VB
Public Enumeration MessageType
```

**C++**<br />
``` C++
public enum class MessageType
```

**F#**<br />
``` F#
type MessageType
```

**JavaScript**<br />
``` JavaScript
GSF.ServiceBus.MessageType = function();
GSF.ServiceBus.MessageType.createEnum('GSF.ServiceBus.MessageType', false);
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:GSF.ServiceBus.MessageType.Topic">**Topic**</td><td>0</td><td><a href="T_GSF_ServiceBus_Message">Message</a> is distributed to all of its registered consumers.</td></tr><tr><td /><td target="F:GSF.ServiceBus.MessageType.Queue">**Queue**</td><td>1</td><td><a href="T_GSF_ServiceBus_Message">Message</a> is distributed to the first of all its registered consumers.</td></tr></table>

## See Also


#### Reference
<a href="N_GSF_ServiceBus">GSF.ServiceBus Namespace</a><br />