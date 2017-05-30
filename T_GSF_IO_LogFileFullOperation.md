# LogFileFullOperation Enumeration
 

Specifies the operation to be performed on the <a href="T_GSF_IO_LogFile">LogFile</a> when it is full.

**Namespace:**&nbsp;<a href="N_GSF_IO">GSF.IO</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public enum LogFileFullOperation
```

**VB**<br />
``` VB
Public Enumeration LogFileFullOperation
```

**C++**<br />
``` C++
public enum class LogFileFullOperation
```

**F#**<br />
``` F#
type LogFileFullOperation
```

**JavaScript**<br />
``` JavaScript
GSF.IO.LogFileFullOperation = function();
GSF.IO.LogFileFullOperation.createEnum('GSF.IO.LogFileFullOperation', false);
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:GSF.IO.LogFileFullOperation.Truncate">**Truncate**</td><td>0</td><td>Truncates the existing entries in the <a href="T_GSF_IO_LogFile">LogFile</a> to make space for new entries.</td></tr><tr><td /><td target="F:GSF.IO.LogFileFullOperation.Rollover">**Rollover**</td><td>1</td><td>Rolls over to a new <a href="T_GSF_IO_LogFile">LogFile</a>, and keeps the full <a href="T_GSF_IO_LogFile">LogFile</a> for reference.</td></tr></table>

## See Also


#### Reference
<a href="N_GSF_IO">GSF.IO Namespace</a><br />