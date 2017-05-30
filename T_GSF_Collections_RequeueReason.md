# RequeueReason Enumeration
 

Enumeration of possible requeue reasons.

**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public enum RequeueReason
```

**VB**<br />
``` VB
Public Enumeration RequeueReason
```

**C++**<br />
``` C++
public enum class RequeueReason
```

**F#**<br />
``` F#
type RequeueReason
```

**JavaScript**<br />
``` JavaScript
GSF.Collections.RequeueReason = function();
GSF.Collections.RequeueReason.createEnum('GSF.Collections.RequeueReason', false);
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:GSF.Collections.RequeueReason.CannotProcess">**CannotProcess**</td><td>0</td><td>Requeuing item since it cannot be processed at this time.</td></tr><tr><td /><td target="F:GSF.Collections.RequeueReason.Exception">**Exception**</td><td>1</td><td>Requeuing item due to an exception.</td></tr><tr><td /><td target="F:GSF.Collections.RequeueReason.Timeout">**Timeout**</td><td>2</td><td>Requeing item due to timeout.</td></tr></table>

## See Also


#### Reference
<a href="N_GSF_Collections">GSF.Collections Namespace</a><br />