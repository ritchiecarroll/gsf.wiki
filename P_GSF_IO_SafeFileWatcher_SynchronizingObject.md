# SafeFileWatcher.SynchronizingObject Property 
 

Gets or sets the object used to marshal the event handler calls issued as a result of a directory change.

**Namespace:**&nbsp;<a href="N_GSF_IO">GSF.IO</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/x1a26ees" target="_blank">ISynchronizeInvoke</a> SynchronizingObject { get; set; }
```

**VB**<br />
``` VB
Public Property SynchronizingObject As <a href="http://msdn2.microsoft.com/en-us/library/x1a26ees" target="_blank">ISynchronizeInvoke</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
property <a href="http://msdn2.microsoft.com/en-us/library/x1a26ees" target="_blank">ISynchronizeInvoke</a>^ SynchronizingObject {
	<a href="http://msdn2.microsoft.com/en-us/library/x1a26ees" target="_blank">ISynchronizeInvoke</a>^ get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/x1a26ees" target="_blank">ISynchronizeInvoke</a>^ value);
}
```

**F#**<br />
``` F#
member SynchronizingObject : <a href="http://msdn2.microsoft.com/en-us/library/x1a26ees" target="_blank">ISynchronizeInvoke</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_SynchronizingObject();
function set_SynchronizingObject(value);
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/x1a26ees" target="_blank">ISynchronizeInvoke</a><br />The <a href="http://msdn2.microsoft.com/en-us/library/x1a26ees" target="_blank">ISynchronizeInvoke</a> that represents the object used to marshal the event handler calls issued as a result of a directory change. The default is null.

## See Also


#### Reference
<a href="T_GSF_IO_SafeFileWatcher">SafeFileWatcher Class</a><br /><a href="N_GSF_IO">GSF.IO Namespace</a><br />