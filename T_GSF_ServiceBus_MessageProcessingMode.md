# MessageProcessingMode Enumeration
 

Indicates how the distribution of <a href="T_GSF_ServiceBus_Message">Message</a>s is processed by the <a href="T_GSF_ServiceBus_ServiceBusService">ServiceBusService</a>.

**Namespace:**&nbsp;<a href="N_GSF_ServiceBus">GSF.ServiceBus</a><br />**Assembly:**&nbsp;GSF.ServiceBus (in GSF.ServiceBus.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public enum MessageProcessingMode
```

**VB**<br />
``` VB
Public Enumeration MessageProcessingMode
```

**C++**<br />
``` C++
public enum class MessageProcessingMode
```

**F#**<br />
``` F#
type MessageProcessingMode
```

**JavaScript**<br />
``` JavaScript
GSF.ServiceBus.MessageProcessingMode = function();
GSF.ServiceBus.MessageProcessingMode.createEnum('GSF.ServiceBus.MessageProcessingMode', false);
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:GSF.ServiceBus.MessageProcessingMode.Parallel">**Parallel**</td><td>0</td><td><a href="T_GSF_ServiceBus_Message">Message</a> distribution is processed in parallel for increased distribution performance.</td></tr><tr><td /><td target="F:GSF.ServiceBus.MessageProcessingMode.Sequential">**Sequential**</td><td>1</td><td><a href="T_GSF_ServiceBus_Message">Message</a> distribution is processed sequentially to preserve <a href="T_GSF_ServiceBus_Message">Message</a> ordering.</td></tr></table>

## See Also


#### Reference
<a href="N_GSF_ServiceBus">GSF.ServiceBus Namespace</a><br />