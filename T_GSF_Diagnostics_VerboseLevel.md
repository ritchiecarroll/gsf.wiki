# VerboseLevel Enumeration
 

General Verbose Levels exposed to the user for application logging.

**Namespace:**&nbsp;<a href="N_GSF_Diagnostics">GSF.Diagnostics</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public enum VerboseLevel
```

**VB**<br />
``` VB
Public Enumeration VerboseLevel
```

**C++**<br />
``` C++
public enum class VerboseLevel
```

**F#**<br />
``` F#
type VerboseLevel
```

**JavaScript**<br />
``` JavaScript
GSF.Diagnostics.VerboseLevel = function();
GSF.Diagnostics.VerboseLevel.createEnum('GSF.Diagnostics.VerboseLevel', false);
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:GSF.Diagnostics.VerboseLevel.None">**None**</td><td>0</td><td>None</td></tr><tr><td /><td target="F:GSF.Diagnostics.VerboseLevel.Low">**Low**</td><td>1</td><td>Component=Error, Framework=Error, Application=Warning</td></tr><tr><td /><td target="F:GSF.Diagnostics.VerboseLevel.Medium">**Medium**</td><td>2</td><td>Component=Warning, Framework=Warning, Application=Info</td></tr><tr><td /><td target="F:GSF.Diagnostics.VerboseLevel.High">**High**</td><td>3</td><td>Component=Info, Framework=Info, Application=Debug</td></tr><tr><td /><td target="F:GSF.Diagnostics.VerboseLevel.Ultra">**Ultra**</td><td>4</td><td>Component=Debug, Framework=Debug, Application=Debug</td></tr><tr><td /><td target="F:GSF.Diagnostics.VerboseLevel.All">**All**</td><td>5</td><td>Component=Debug, Framework=Debug, Application=Debug, Include Suppressed Logs.</td></tr></table>

## See Also


#### Reference
<a href="N_GSF_Diagnostics">GSF.Diagnostics Namespace</a><br />