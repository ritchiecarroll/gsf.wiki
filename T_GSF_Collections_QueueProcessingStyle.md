# QueueProcessingStyle Enumeration
 

Enumeration of possible <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a> processing styles.

**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public enum QueueProcessingStyle
```

**VB**<br />
``` VB
Public Enumeration QueueProcessingStyle
```

**C++**<br />
``` C++
public enum class QueueProcessingStyle
```

**F#**<br />
``` F#
type QueueProcessingStyle
```

**JavaScript**<br />
``` JavaScript
GSF.Collections.QueueProcessingStyle = function();
GSF.Collections.QueueProcessingStyle.createEnum('GSF.Collections.QueueProcessingStyle', false);
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:GSF.Collections.QueueProcessingStyle.OneAtATime">**OneAtATime**</td><td>0</td><td>Defines <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a> processing delegate to process only one item at a time.</td></tr><tr><td /><td target="F:GSF.Collections.QueueProcessingStyle.ManyAtOnce">**ManyAtOnce**</td><td>1</td><td>Defines <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a> processing delegate to process all currently available items in the <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>. Items are passed into delegate as an array.</td></tr></table>

## See Also


#### Reference
<a href="N_GSF_Collections">GSF.Collections Namespace</a><br />