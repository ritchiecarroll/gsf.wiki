# CompatibleCancellationToken&nbsp;Implicit Conversion (CancellationToken to CompatibleCancellationToken)
 

Implicitly converts existing system cancellation token to a <a href="T_GSF_Threading_CompatibleCancellationToken">CompatibleCancellationToken</a>.

**Namespace:**&nbsp;<a href="N_GSF_Threading">GSF.Threading</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static implicit operator <a href="T_GSF_Threading_CompatibleCancellationToken">CompatibleCancellationToken</a> (
	<a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">CancellationToken</a> token
)
```

**VB**<br />
``` VB
Public Shared Widening Operator CType ( 
	token As <a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">CancellationToken</a>
) As <a href="T_GSF_Threading_CompatibleCancellationToken">CompatibleCancellationToken</a>
```

**C++**<br />
``` C++
static implicit operator <a href="T_GSF_Threading_CompatibleCancellationToken">CompatibleCancellationToken</a>^ (
	<a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">CancellationToken</a> token
)
```

**F#**<br />
``` F#

```

**JavaScript**<br />
``` JavaScript

```


#### Parameters
&nbsp;<dl><dt>token</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">System.Threading.CancellationToken</a><br />Existing system cancellation token that is converted to a <a href="T_GSF_Threading_CompatibleCancellationToken">CompatibleCancellationToken</a>.</dd></dl>

#### Return Value
Type: <a href="T_GSF_Threading_CompatibleCancellationToken">CompatibleCancellationToken</a><br />A <a href="T_GSF_Threading_CompatibleCancellationToken">CompatibleCancellationToken</a> based on an existing system cancellation token.

## See Also


#### Reference
<a href="T_GSF_Threading_CompatibleCancellationToken">CompatibleCancellationToken Class</a><br /><a href="Overload_GSF_Threading_CompatibleCancellationToken_op_Implicit">Implicit Overload</a><br /><a href="N_GSF_Threading">GSF.Threading Namespace</a><br />