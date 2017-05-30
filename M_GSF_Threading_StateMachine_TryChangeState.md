# StateMachine.TryChangeState Method 
 

Attempts to change the state of this machine from  to .

**Namespace:**&nbsp;<a href="N_GSF_Threading">GSF.Threading</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> TryChangeState(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> prevState,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> nextState
)
```

**VB**<br />
``` VB
Public Function TryChangeState ( 
	prevState As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	nextState As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> TryChangeState(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> prevState, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> nextState
)
```

**F#**<br />
``` F#
member TryChangeState : 
        prevState : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        nextState : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 

```

**JavaScript**<br />
``` JavaScript
function TryChangeState(prevState, nextState);
```


#### Parameters
&nbsp;<dl><dt>prevState</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The state to change from</dd><dt>nextState</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The state to change to</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />True if the state changed from the previous state to the next state. False if unsuccessful.

## See Also


#### Reference
<a href="T_GSF_Threading_StateMachine">StateMachine Class</a><br /><a href="N_GSF_Threading">GSF.Threading Namespace</a><br />