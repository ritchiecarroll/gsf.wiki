# MessageSuppression Enumeration
 

Indicates the suppression level that this message received

**Namespace:**&nbsp;<a href="N_GSF_Diagnostics">GSF.Diagnostics</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public enum MessageSuppression
```

**VB**<br />
``` VB
Public Enumeration MessageSuppression
```

**C++**<br />
``` C++
public enum class MessageSuppression
```

**F#**<br />
``` F#
type MessageSuppression
```

**JavaScript**<br />
``` JavaScript
GSF.Diagnostics.MessageSuppression = function();
GSF.Diagnostics.MessageSuppression.createEnum('GSF.Diagnostics.MessageSuppression', false);
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:GSF.Diagnostics.MessageSuppression.None">**None**</td><td>0</td><td>This message did not receive a suppression level.</td></tr><tr><td /><td target="F:GSF.Diagnostics.MessageSuppression.Standard">**Standard**</td><td>1</td><td>Indicates that the message rate is slightly over normal levels. Only subscribers specifically asking for this suppression level will receive this message.</td></tr><tr><td /><td target="F:GSF.Diagnostics.MessageSuppression.Heavy">**Heavy**</td><td>2</td><td>Indicates that the message rate is heavily over normal levels. Only subscribers specifically asking for this suppression level will receive this message.</td></tr><tr><td /><td target="F:GSF.Diagnostics.MessageSuppression.Severe">**Severe**</td><td>3</td><td>Indicates that the message rate is severely over normal levels. Only subscribers specifically asking for this suppression level will receive this message.</td></tr></table>

## See Also


#### Reference
<a href="N_GSF_Diagnostics">GSF.Diagnostics Namespace</a><br />