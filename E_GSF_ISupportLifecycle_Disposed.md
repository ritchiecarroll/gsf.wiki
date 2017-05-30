# ISupportLifecycle.Disposed Event
 

Raised after the source object has been properly disposed.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
event <a href="http://msdn2.microsoft.com/en-us/library/xhb70ccc" target="_blank">EventHandler</a> Disposed
```

**VB**<br />
``` VB
Event Disposed As <a href="http://msdn2.microsoft.com/en-us/library/xhb70ccc" target="_blank">EventHandler</a>
```

**C++**<br />
``` C++
 event <a href="http://msdn2.microsoft.com/en-us/library/xhb70ccc" target="_blank">EventHandler</a>^ Disposed {
	void add (<a href="http://msdn2.microsoft.com/en-us/library/xhb70ccc" target="_blank">EventHandler</a>^ value);
	void remove (<a href="http://msdn2.microsoft.com/en-us/library/xhb70ccc" target="_blank">EventHandler</a>^ value);
}
```

**F#**<br />
``` F#
abstract Disposed : IEvent<<a href="http://msdn2.microsoft.com/en-us/library/xhb70ccc" target="_blank">EventHandler</a>,
    <a href="http://msdn2.microsoft.com/en-us/library/118wxtk3" target="_blank">EventArgs</a>>

```

**JavaScript**<br />
``` JavaScript
function add_Disposed(value);
function remove_Disposed(value);
```


#### Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/xhb70ccc" target="_blank">System.EventHandler</a>

## See Also


#### Reference
<a href="T_GSF_ISupportLifecycle">ISupportLifecycle Interface</a><br /><a href="N_GSF">GSF Namespace</a><br />