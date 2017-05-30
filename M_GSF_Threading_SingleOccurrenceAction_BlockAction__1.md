# SingleOccurrenceAction.BlockAction(*T*) Method (Func(*T*), Func(*T*))
 

Attempts to block this class from being signaled.

**Namespace:**&nbsp;<a href="N_GSF_Threading">GSF.Threading</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public T BlockAction<T>(
	<a href="http://msdn2.microsoft.com/en-us/library/bb534960" target="_blank">Func</a><T> executeIfSuccessful,
	<a href="http://msdn2.microsoft.com/en-us/library/bb534960" target="_blank">Func</a><T> executeIfFailed
)

```

**VB**<br />
``` VB
Public Function BlockAction(Of T) ( 
	executeIfSuccessful As <a href="http://msdn2.microsoft.com/en-us/library/bb534960" target="_blank">Func</a>(Of T),
	executeIfFailed As <a href="http://msdn2.microsoft.com/en-us/library/bb534960" target="_blank">Func</a>(Of T)
) As T
```

**C++**<br />
``` C++
public:
generic<typename T>
T BlockAction(
	<a href="http://msdn2.microsoft.com/en-us/library/bb534960" target="_blank">Func</a><T>^ executeIfSuccessful, 
	<a href="http://msdn2.microsoft.com/en-us/library/bb534960" target="_blank">Func</a><T>^ executeIfFailed
)
```

**F#**<br />
``` F#
member BlockAction : 
        executeIfSuccessful : <a href="http://msdn2.microsoft.com/en-us/library/bb534960" target="_blank">Func</a><'T> * 
        executeIfFailed : <a href="http://msdn2.microsoft.com/en-us/library/bb534960" target="_blank">Func</a><'T> -> 'T 

```

**JavaScript**<br />
``` JavaScript

```


#### Parameters
&nbsp;<dl><dt>executeIfSuccessful</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb534960" target="_blank">System.Func</a>(*T*)<br />A callback to execute if the block was successful</dd><dt>executeIfFailed</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb534960" target="_blank">System.Func</a>(*T*)<br />A callback to execute if the block was unsuccessful</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>\[Missing <typeparam name="T"/> documentation for "M:GSF.Threading.SingleOccurrenceAction.BlockAction``1(System.Func{``0},System.Func{``0})"\]</dd></dl>

#### Return Value
Type: *T*<br />\[Missing <returns> documentation for "M:GSF.Threading.SingleOccurrenceAction.BlockAction``1(System.Func{``0},System.Func{``0})"\]

## See Also


#### Reference
<a href="T_GSF_Threading_SingleOccurrenceAction">SingleOccurrenceAction Class</a><br /><a href="Overload_GSF_Threading_SingleOccurrenceAction_BlockAction">BlockAction Overload</a><br /><a href="N_GSF_Threading">GSF.Threading Namespace</a><br />