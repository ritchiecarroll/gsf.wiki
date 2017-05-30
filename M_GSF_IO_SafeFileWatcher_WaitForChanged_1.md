# SafeFileWatcher.WaitForChanged Method (WatcherChangeTypes, Int32)
 

A synchronous method that returns a structure that contains specific information on the change that occurred, given the type of change you want to monitor and the time (in milliseconds) to wait before timing out.

**Namespace:**&nbsp;<a href="N_GSF_IO">GSF.IO</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/kc3t9st2" target="_blank">WaitForChangedResult</a> WaitForChanged(
	<a href="http://msdn2.microsoft.com/en-us/library/t6xf43e0" target="_blank">WatcherChangeTypes</a> changeType,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> timeout
)
```

**VB**<br />
``` VB
Public Function WaitForChanged ( 
	changeType As <a href="http://msdn2.microsoft.com/en-us/library/t6xf43e0" target="_blank">WatcherChangeTypes</a>,
	timeout As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/kc3t9st2" target="_blank">WaitForChangedResult</a>
```

**C++**<br />
``` C++
public:
<a href="http://msdn2.microsoft.com/en-us/library/kc3t9st2" target="_blank">WaitForChangedResult</a> WaitForChanged(
	<a href="http://msdn2.microsoft.com/en-us/library/t6xf43e0" target="_blank">WatcherChangeTypes</a> changeType, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> timeout
)
```

**F#**<br />
``` F#
member WaitForChanged : 
        changeType : <a href="http://msdn2.microsoft.com/en-us/library/t6xf43e0" target="_blank">WatcherChangeTypes</a> * 
        timeout : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> <a href="http://msdn2.microsoft.com/en-us/library/kc3t9st2" target="_blank">WaitForChangedResult</a> 

```

**JavaScript**<br />
``` JavaScript
function WaitForChanged(changeType, timeout);
```


#### Parameters
&nbsp;<dl><dt>changeType</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/t6xf43e0" target="_blank">System.IO.WatcherChangeTypes</a><br />The <a href="http://msdn2.microsoft.com/en-us/library/t6xf43e0" target="_blank">WatcherChangeTypes</a> to watch for.</dd><dt>timeout</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The time (in milliseconds) to wait before timing out.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/kc3t9st2" target="_blank">WaitForChangedResult</a><br />A <a href="http://msdn2.microsoft.com/en-us/library/kc3t9st2" target="_blank">WaitForChangedResult</a> that contains specific information on the change that occurred.

## See Also


#### Reference
<a href="T_GSF_IO_SafeFileWatcher">SafeFileWatcher Class</a><br /><a href="Overload_GSF_IO_SafeFileWatcher_WaitForChanged">WaitForChanged Overload</a><br /><a href="N_GSF_IO">GSF.IO Namespace</a><br />