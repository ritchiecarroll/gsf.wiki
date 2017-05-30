# CompatibleCancellationToken&nbsp;Implicit Conversion (CancellationTokenSource to CompatibleCancellationToken)
 

Implicitly converts existing system cancellation token source to a <a href="T_GSF_Threading_CompatibleCancellationToken">CompatibleCancellationToken</a>.

**Namespace:**&nbsp;<a href="N_GSF_Threading">GSF.Threading</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static implicit operator <a href="T_GSF_Threading_CompatibleCancellationToken">CompatibleCancellationToken</a> (
	<a href="http://msdn2.microsoft.com/en-us/library/dd321629" target="_blank">CancellationTokenSource</a> source
)
```

**VB**<br />
``` VB
Public Shared Widening Operator CType ( 
	source As <a href="http://msdn2.microsoft.com/en-us/library/dd321629" target="_blank">CancellationTokenSource</a>
) As <a href="T_GSF_Threading_CompatibleCancellationToken">CompatibleCancellationToken</a>
```

**C++**<br />
``` C++
static implicit operator <a href="T_GSF_Threading_CompatibleCancellationToken">CompatibleCancellationToken</a>^ (
	<a href="http://msdn2.microsoft.com/en-us/library/dd321629" target="_blank">CancellationTokenSource</a>^ source
)
```

**F#**<br />
``` F#

```

**JavaScript**<br />
``` JavaScript

```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/dd321629" target="_blank">System.Threading.CancellationTokenSource</a><br />Existing system cancellation token source that is converted to a <a href="T_GSF_Threading_CompatibleCancellationToken">CompatibleCancellationToken</a>.</dd></dl>

#### Return Value
Type: <a href="T_GSF_Threading_CompatibleCancellationToken">CompatibleCancellationToken</a><br />A <a href="T_GSF_Threading_CompatibleCancellationToken">CompatibleCancellationToken</a> based on an existing system cancellation token source.

## See Also


#### Reference
<a href="T_GSF_Threading_CompatibleCancellationToken">CompatibleCancellationToken Class</a><br /><a href="Overload_GSF_Threading_CompatibleCancellationToken_op_Implicit">Implicit Overload</a><br /><a href="N_GSF_Threading">GSF.Threading Namespace</a><br />