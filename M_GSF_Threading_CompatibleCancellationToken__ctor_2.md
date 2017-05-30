# CompatibleCancellationToken Constructor (CancellationTokenSource)
 

Creates a <a href="T_GSF_Threading_CompatibleCancellationToken">CompatibleCancellationToken</a> based on an existing system cancellation token source.

**Namespace:**&nbsp;<a href="N_GSF_Threading">GSF.Threading</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public CompatibleCancellationToken(
	<a href="http://msdn2.microsoft.com/en-us/library/dd321629" target="_blank">CancellationTokenSource</a> source
)
```

**VB**<br />
``` VB
Public Sub New ( 
	source As <a href="http://msdn2.microsoft.com/en-us/library/dd321629" target="_blank">CancellationTokenSource</a>
)
```

**C++**<br />
``` C++
public:
CompatibleCancellationToken(
	<a href="http://msdn2.microsoft.com/en-us/library/dd321629" target="_blank">CancellationTokenSource</a>^ source
)
```

**F#**<br />
``` F#
new : 
        source : <a href="http://msdn2.microsoft.com/en-us/library/dd321629" target="_blank">CancellationTokenSource</a> -> CompatibleCancellationToken
```

**JavaScript**<br />
``` JavaScript
GSF.Threading.CompatibleCancellationToken = function(source);
```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/dd321629" target="_blank">System.Threading.CancellationTokenSource</a><br />Existing system cancellation token source.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Threading_CompatibleCancellationToken">CompatibleCancellationToken Class</a><br /><a href="Overload_GSF_Threading_CompatibleCancellationToken__ctor">CompatibleCancellationToken Overload</a><br /><a href="N_GSF_Threading">GSF.Threading Namespace</a><br />