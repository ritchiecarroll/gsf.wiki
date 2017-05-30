# Adapter.StatusUpdate Event
 

Occurs when the <a href="T_GSF_Adapters_Adapter">Adapter</a> wants to provide a status update.

**Namespace:**&nbsp;<a href="N_GSF_Adapters">GSF.Adapters</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public event <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_2">EventArgs</a><<a href="T_GSF_UpdateType">UpdateType</a>, <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>>> StatusUpdate
```

**VB**<br />
``` VB
Public Event StatusUpdate As <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a>(Of <a href="T_GSF_EventArgs_2">EventArgs</a>(Of <a href="T_GSF_UpdateType">UpdateType</a>, <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>))
```

**C++**<br />
``` C++
public:
virtual  event <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_2">EventArgs</a><<a href="T_GSF_UpdateType">UpdateType</a>, <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^>^>^ StatusUpdate {
	void add (<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_2">EventArgs</a><<a href="T_GSF_UpdateType">UpdateType</a>, <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^>^>^ value);
	void remove (<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_2">EventArgs</a><<a href="T_GSF_UpdateType">UpdateType</a>, <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^>^>^ value);
}
```

**F#**<br />
``` F#
abstract StatusUpdate : IEvent<<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_2">EventArgs</a><<a href="T_GSF_UpdateType">UpdateType</a>, <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>>>,
    <a href="T_GSF_EventArgs_2">EventArgs</a><<a href="T_GSF_UpdateType">UpdateType</a>, <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>>>
override StatusUpdate : IEvent<<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_2">EventArgs</a><<a href="T_GSF_UpdateType">UpdateType</a>, <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>>>,
    <a href="T_GSF_EventArgs_2">EventArgs</a><<a href="T_GSF_UpdateType">UpdateType</a>, <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>>>
```

**JavaScript**<br />
``` JavaScript
function add_StatusUpdate(value);
function remove_StatusUpdate(value);
```


#### Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">System.EventHandler</a>(<a href="T_GSF_EventArgs_2">EventArgs</a>(<a href="T_GSF_UpdateType">UpdateType</a>, <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>))

#### Implements
<a href="E_GSF_Adapters_IAdapter_StatusUpdate">IAdapter.StatusUpdate</a><br />

## Remarks
<a href="F_GSF_EventArgs_2_Argument1">Argument1</a> is the <a href="T_GSF_UpdateType">UpdateType</a>.<br /><a href="F_GSF_EventArgs_2_Argument2">Argument2</a> is the update message.

## See Also


#### Reference
<a href="T_GSF_Adapters_Adapter">Adapter Class</a><br /><a href="N_GSF_Adapters">GSF.Adapters Namespace</a><br />