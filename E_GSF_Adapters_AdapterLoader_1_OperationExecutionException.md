# AdapterLoader(*T*).OperationExecutionException Event
 

Occurs when an <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> is encountered while executing a queued operation on one the <a href="P_GSF_Adapters_AdapterLoader_1_Adapters">Adapters</a>.

**Namespace:**&nbsp;<a href="N_GSF_Adapters">GSF.Adapters</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public event <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_2">EventArgs</a><T, <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>>> OperationExecutionException
```

**VB**<br />
``` VB
Public Event OperationExecutionException As <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a>(Of <a href="T_GSF_EventArgs_2">EventArgs</a>(Of T, <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>))
```

**C++**<br />
``` C++
public:
 event <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_2">EventArgs</a><T, <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>^>^>^ OperationExecutionException {
	void add (<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_2">EventArgs</a><T, <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>^>^>^ value);
	void remove (<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_2">EventArgs</a><T, <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>^>^>^ value);
}
```

**F#**<br />
``` F#
member OperationExecutionException : IEvent<<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_2">EventArgs</a><'T, <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>>>,
    <a href="T_GSF_EventArgs_2">EventArgs</a><'T, <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>>>

```

**JavaScript**<br />
``` JavaScript
function add_OperationExecutionException(value);
function remove_OperationExecutionException(value);
```


#### Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">System.EventHandler</a>(<a href="T_GSF_EventArgs_2">EventArgs</a>(<a href="T_GSF_Adapters_AdapterLoader_1">*T*</a>, <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>))

## Remarks
<a href="F_GSF_EventArgs_2_Argument1">Argument1</a> is the adapter on which the operation was being executed.<br /><a href="F_GSF_EventArgs_2_Argument2">Argument2</a> is the <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> encountered when executing an operation on the adapter.

## See Also


#### Reference
<a href="T_GSF_Adapters_AdapterLoader_1">AdapterLoader(T) Class</a><br /><a href="N_GSF_Adapters">GSF.Adapters Namespace</a><br />