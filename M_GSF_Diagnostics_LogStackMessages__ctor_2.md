# LogStackMessages Constructor (Stream)
 

Loads stack messages from the stream.

**Namespace:**&nbsp;<a href="N_GSF_Diagnostics">GSF.Diagnostics</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public LogStackMessages(
	<a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> stream
)
```

**VB**<br />
``` VB
Public Sub New ( 
	stream As <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>
)
```

**C++**<br />
``` C++
public:
LogStackMessages(
	<a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>^ stream
)
```

**F#**<br />
``` F#
new : 
        stream : <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> -> LogStackMessages
```

**JavaScript**<br />
``` JavaScript
GSF.Diagnostics.LogStackMessages = function(stream);
```


#### Parameters
&nbsp;<dl><dt>stream</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">System.IO.Stream</a><br />the stream to load from</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/haz8083y" target="_blank">VersionNotFoundException</a></td><td>if the version is not recognized.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Diagnostics_LogStackMessages">LogStackMessages Class</a><br /><a href="Overload_GSF_Diagnostics_LogStackMessages__ctor">LogStackMessages Overload</a><br /><a href="N_GSF_Diagnostics">GSF.Diagnostics Namespace</a><br />