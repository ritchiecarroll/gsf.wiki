# CompatibleCancellationToken&nbsp;Implicit Conversion (CompatibleCancellationToken to CancellationTokenSource)
 

Implicitly converts a <a href="T_GSF_Threading_CompatibleCancellationToken">CompatibleCancellationToken</a> to an associated <a href="http://msdn2.microsoft.com/en-us/library/dd321629" target="_blank">CancellationTokenSource</a>.

**Namespace:**&nbsp;<a href="N_GSF_Threading">GSF.Threading</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static implicit operator <a href="http://msdn2.microsoft.com/en-us/library/dd321629" target="_blank">CancellationTokenSource</a> (
	<a href="T_GSF_Threading_CompatibleCancellationToken">CompatibleCancellationToken</a> token
)
```

**VB**<br />
``` VB
Public Shared Widening Operator CType ( 
	token As <a href="T_GSF_Threading_CompatibleCancellationToken">CompatibleCancellationToken</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/dd321629" target="_blank">CancellationTokenSource</a>
```

**C++**<br />
``` C++
static implicit operator <a href="http://msdn2.microsoft.com/en-us/library/dd321629" target="_blank">CancellationTokenSource</a>^ (
	<a href="T_GSF_Threading_CompatibleCancellationToken">CompatibleCancellationToken</a>^ token
)
```

**F#**<br />
``` F#

```

**JavaScript**<br />
``` JavaScript

```


#### Parameters
&nbsp;<dl><dt>token</dt><dd>Type: <a href="T_GSF_Threading_CompatibleCancellationToken">GSF.Threading.CompatibleCancellationToken</a><br />Existing GSF cancellation token that is converted to an associated <a href="http://msdn2.microsoft.com/en-us/library/dd321629" target="_blank">CancellationTokenSource</a>.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/dd321629" target="_blank">CancellationTokenSource</a><br />A <a href="T_GSF_Threading_CancellationToken">CancellationToken</a> based on an existing GSF cancellation token.

## See Also


#### Reference
<a href="T_GSF_Threading_CompatibleCancellationToken">CompatibleCancellationToken Class</a><br /><a href="Overload_GSF_Threading_CompatibleCancellationToken_op_Implicit">Implicit Overload</a><br /><a href="N_GSF_Threading">GSF.Threading Namespace</a><br />