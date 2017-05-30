# ObjectState(*TState*) Constructor (String, *TState*, *TState*)
 

Initializes a new instance of the <a href="T_GSF_ObjectState_1">ObjectState(TState)</a> class.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public ObjectState(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> objectName,
	TState currentState,
	TState previousState
)
```

**VB**<br />
``` VB
Public Sub New ( 
	objectName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	currentState As TState,
	previousState As TState
)
```

**C++**<br />
``` C++
public:
ObjectState(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ objectName, 
	TState currentState, 
	TState previousState
)
```

**F#**<br />
``` F#
new : 
        objectName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        currentState : 'TState * 
        previousState : 'TState -> ObjectState
```

**JavaScript**<br />
``` JavaScript
GSF.ObjectState = function(objectName, currentState, previousState);
```


#### Parameters
&nbsp;<dl><dt>objectName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The text label for the object whose state is being tracked.</dd><dt>currentState</dt><dd>Type: <a href="T_GSF_ObjectState_1">*TState*</a><br />The current state of the object.</dd><dt>previousState</dt><dd>Type: <a href="T_GSF_ObjectState_1">*TState*</a><br />The previous state of the object.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_ObjectState_1">ObjectState(TState) Class</a><br /><a href="Overload_GSF_ObjectState_1__ctor">ObjectState(TState) Overload</a><br /><a href="N_GSF">GSF Namespace</a><br />