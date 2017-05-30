# ProcessQueue(*T*).CancellationToken Property 
 

Gets the per processing thread cancellation token to check when a <a href="P_GSF_Collections_ProcessQueue_1_ProcessTimeout">ProcessTimeout</a> is specified.

**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="T_GSF_Threading_ICancellationToken">ICancellationToken</a> CancellationToken { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property CancellationToken As <a href="T_GSF_Threading_ICancellationToken">ICancellationToken</a>
	Get
```

**C++**<br />
``` C++
public:
property <a href="T_GSF_Threading_ICancellationToken">ICancellationToken</a>^ CancellationToken {
	<a href="T_GSF_Threading_ICancellationToken">ICancellationToken</a>^ get ();
}
```

**F#**<br />
``` F#
member CancellationToken : <a href="T_GSF_Threading_ICancellationToken">ICancellationToken</a> with get

```

**JavaScript**<br />
``` JavaScript
function get_CancellationToken();

```


#### Property Value
Type: <a href="T_GSF_Threading_ICancellationToken">ICancellationToken</a>

## Remarks
This token should be checked in the user implemented <a href="P_GSF_Collections_ProcessQueue_1_ProcessItemFunction">ProcessItemFunction</a> or <a href="P_GSF_Collections_ProcessQueue_1_ProcessItemsFunction">ProcessItemsFunction</a> to determine if a timeout has occurred so that the code can cleanly exit.

## See Also


#### Reference
<a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T) Class</a><br /><a href="N_GSF_Collections">GSF.Collections Namespace</a><br />