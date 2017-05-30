# CompatibleCancellationToken Constructor (CancellationToken)
 

Creates a <a href="T_GSF_Threading_CompatibleCancellationToken">CompatibleCancellationToken</a> based on an existing system cancellation token.

**Namespace:**&nbsp;<a href="N_GSF_Threading">GSF.Threading</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public CompatibleCancellationToken(
	<a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">CancellationToken</a> token
)
```

**VB**<br />
``` VB
Public Sub New ( 
	token As <a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">CancellationToken</a>
)
```

**C++**<br />
``` C++
public:
CompatibleCancellationToken(
	<a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">CancellationToken</a> token
)
```

**F#**<br />
``` F#
new : 
        token : <a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">CancellationToken</a> -> CompatibleCancellationToken
```

**JavaScript**<br />
``` JavaScript
GSF.Threading.CompatibleCancellationToken = function(token);
```


#### Parameters
&nbsp;<dl><dt>token</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">System.Threading.CancellationToken</a><br />Existing system token.</dd></dl>

## Remarks
A <a href="T_GSF_Threading_CompatibleCancellationToken">CompatibleCancellationToken</a> created from an existing system cancellation token cannot be cancelled since the source for the provided token will not be available.

## See Also


#### Reference
<a href="T_GSF_Threading_CompatibleCancellationToken">CompatibleCancellationToken Class</a><br /><a href="Overload_GSF_Threading_CompatibleCancellationToken__ctor">CompatibleCancellationToken Overload</a><br /><a href="N_GSF_Threading">GSF.Threading Namespace</a><br />