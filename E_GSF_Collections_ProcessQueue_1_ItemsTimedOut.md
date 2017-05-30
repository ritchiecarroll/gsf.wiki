# ProcessQueue(*T*).ItemsTimedOut Event
 

Event that is raised if the processing time for an array of items exceeds the specified process timeout.

**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public event <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><T[]>> ItemsTimedOut
```

**VB**<br />
``` VB
Public Event ItemsTimedOut As <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a>(Of <a href="T_GSF_EventArgs_1">EventArgs</a>(Of T()))
```

**C++**<br />
``` C++
public:
 event <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><array<T>^>^>^ ItemsTimedOut {
	void add (<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><array<T>^>^>^ value);
	void remove (<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><array<T>^>^>^ value);
}
```

**F#**<br />
``` F#
member ItemsTimedOut : IEvent<<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><'T[]>>,
    <a href="T_GSF_EventArgs_1">EventArgs</a><'T[]>>

```

**JavaScript**<br />
``` JavaScript
function add_ItemsTimedOut(value);
function remove_ItemsTimedOut(value);
```


#### Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">System.EventHandler</a>(<a href="T_GSF_EventArgs_1">EventArgs</a>(<a href="T_GSF_Collections_ProcessQueue_1">*T*</a>[]))

## Remarks

Allows custom handling of items that took too long to process.

Raised only when ProcessingStyle = ManyAtOnce (i.e., <a href="P_GSF_Collections_ProcessQueue_1_ProcessItemsFunction">ProcessItemsFunction</a> is defined).


## See Also


#### Reference
<a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T) Class</a><br /><a href="N_GSF_Collections">GSF.Collections Namespace</a><br />