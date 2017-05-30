# MessageLevel Enumeration
 

The level of importance of a message that is being raised. Increasing from Debug, Info, Warning, Error, Critical. None can be specified, but this indicates an importance level cannot be properly identified, and the message will be routed based on <a href="T_GSF_Diagnostics_MessageFlags">MessageFlags</a>.

**Namespace:**&nbsp;<a href="N_GSF_Diagnostics">GSF.Diagnostics</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public enum MessageLevel
```

**VB**<br />
``` VB
Public Enumeration MessageLevel
```

**C++**<br />
``` C++
public enum class MessageLevel
```

**F#**<br />
``` F#
type MessageLevel
```

**JavaScript**<br />
``` JavaScript
GSF.Diagnostics.MessageLevel = function();
GSF.Diagnostics.MessageLevel.createEnum('GSF.Diagnostics.MessageLevel', false);
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:GSF.Diagnostics.MessageLevel.NA">**NA**</td><td>0</td><td>Indicates a level that cannot be generally subscribed to. In this case, the message can only be subscribed to if a <a href="T_GSF_Diagnostics_MessageFlags">MessageFlags</a> is subscribed to. Example: First Chance AppDomain Exceptions could fall under here because it's impossible to assign the risk of this king of exception. Instead the SystemHealth flag will be raised.</td></tr><tr><td /><td target="F:GSF.Diagnostics.MessageLevel.Debug">**Debug**</td><td>1</td><td>Indicates a message that may assist in debugging code and generally serves no additional purpose.</td></tr><tr><td /><td target="F:GSF.Diagnostics.MessageLevel.Info">**Info**</td><td>2</td><td>Indicates that the message is informational. No action should be taken for these type of messages.</td></tr><tr><td /><td target="F:GSF.Diagnostics.MessageLevel.Warning">**Warning**</td><td>3</td><td>Indicates that something happened that might adversely affect the system's operation. This level can also be used for expected errors. Warnings can be precursors to errors in the system.</td></tr><tr><td /><td target="F:GSF.Diagnostics.MessageLevel.Error">**Error**</td><td>4</td><td>Indicates that something happened that might adversely affect the system's operation. This level should be reserved for errors that are not expected to occur. These are non-urgent failures to the system.</td></tr><tr><td /><td target="F:GSF.Diagnostics.MessageLevel.Critical">**Critical**</td><td>5</td><td>Indicates that something happened that will render certain components useless. These errors can be recovered from. An example case would be one of those "this should never happen" errors that were likely not handled properly and thus could eventually make the system unstable or unusable.</td></tr></table>

## See Also


#### Reference
<a href="N_GSF_Diagnostics">GSF.Diagnostics Namespace</a><br />