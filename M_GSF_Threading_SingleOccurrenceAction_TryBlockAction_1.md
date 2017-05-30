# SingleOccurrenceAction.TryBlockAction Method (Boolean)
 

Attempts to block this class from being signaled. Be sure to call within a using block.

**Namespace:**&nbsp;<a href="N_GSF_Threading">GSF.Threading</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="T_GSF_Threading_DisposableCallback">DisposableCallback</a> TryBlockAction(
	out <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> success
)
```

**VB**<br />
``` VB
Public Function TryBlockAction ( 
	<<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>> ByRef success As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
) As <a href="T_GSF_Threading_DisposableCallback">DisposableCallback</a>
```

**C++**<br />
``` C++
public:
<a href="T_GSF_Threading_DisposableCallback">DisposableCallback</a> TryBlockAction(
	[<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>] <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a>% success
)
```

**F#**<br />
``` F#
member TryBlockAction : 
        success : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> byref -> <a href="T_GSF_Threading_DisposableCallback">DisposableCallback</a> 

```

**JavaScript**<br />
``` JavaScript
function TryBlockAction(success);
```


#### Parameters
&nbsp;<dl><dt>success</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />A bool to notify if entering the block was a success</dd></dl>

#### Return Value
Type: <a href="T_GSF_Threading_DisposableCallback">DisposableCallback</a><br />\[Missing <returns> documentation for "M:GSF.Threading.SingleOccurrenceAction.TryBlockAction(System.Boolean@)"\]

## See Also


#### Reference
<a href="T_GSF_Threading_SingleOccurrenceAction">SingleOccurrenceAction Class</a><br /><a href="Overload_GSF_Threading_SingleOccurrenceAction_TryBlockAction">TryBlockAction Overload</a><br /><a href="N_GSF_Threading">GSF.Threading Namespace</a><br />