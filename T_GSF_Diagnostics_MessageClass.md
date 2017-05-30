# MessageClass Enumeration
 

Gets the classification of the message.

**Namespace:**&nbsp;<a href="N_GSF_Diagnostics">GSF.Diagnostics</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public enum MessageClass
```

**VB**<br />
``` VB
Public Enumeration MessageClass
```

**C++**<br />
``` C++
public enum class MessageClass
```

**F#**<br />
``` F#
type MessageClass
```

**JavaScript**<br />
``` JavaScript
GSF.Diagnostics.MessageClass = function();
GSF.Diagnostics.MessageClass.createEnum('GSF.Diagnostics.MessageClass', false);
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:GSF.Diagnostics.MessageClass.Component">**Component**</td><td>0</td><td>Messages that come from core components. These messages are for classes that are not working towards a specific framework or application, but can generally be used.</td></tr><tr><td /><td target="F:GSF.Diagnostics.MessageClass.Framework">**Framework**</td><td>1</td><td>Messages from higher level software components. A framework is what makes the underlying application work and is the assimilation of components for a specific purpose. Use this if the intent is that this code will be shared among many different applications and may be implemented differently in those applications. This is different from Component as it has a more specific and defined purpose.</td></tr><tr><td /><td target="F:GSF.Diagnostics.MessageClass.Application">**Application**</td><td>2</td><td>These messages are for the highest layer of an application. Messages like 'Application X is starting up, shutting down' would go here.</td></tr></table>

## See Also


#### Reference
<a href="N_GSF_Diagnostics">GSF.Diagnostics Namespace</a><br />