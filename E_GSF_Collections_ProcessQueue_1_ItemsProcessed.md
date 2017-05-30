# ProcessQueue(*T*).ItemsProcessed Event
 

Event that is raised after an array of items have been successfully processed.

**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public event <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><T[]>> ItemsProcessed
```

**VB**<br />
``` VB
Public Event ItemsProcessed As <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a>(Of <a href="T_GSF_EventArgs_1">EventArgs</a>(Of T()))
```

**C++**<br />
``` C++
public:
 event <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><array<T>^>^>^ ItemsProcessed {
	void add (<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><array<T>^>^>^ value);
	void remove (<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><array<T>^>^>^ value);
}
```

**F#**<br />
``` F#
member ItemsProcessed : IEvent<<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><'T[]>>,
    <a href="T_GSF_EventArgs_1">EventArgs</a><'T[]>>

```

**JavaScript**<br />
``` JavaScript
function add_ItemsProcessed(value);
function remove_ItemsProcessed(value);
```


#### Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">System.EventHandler</a>(<a href="T_GSF_EventArgs_1">EventArgs</a>(<a href="T_GSF_Collections_ProcessQueue_1">*T*</a>[]))

## Remarks

Allows custom handling of successfully processed items.

Allows notification when an item has completed processing in the allowed amount of time, if a process timeout is specified.

Raised only when when ProcessingStyle = ManyAtOnce (i.e., <a href="P_GSF_Collections_ProcessQueue_1_ProcessItemsFunction">ProcessItemsFunction</a> is defined).


## See Also


#### Reference
<a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T) Class</a><br /><a href="N_GSF_Collections">GSF.Collections Namespace</a><br />