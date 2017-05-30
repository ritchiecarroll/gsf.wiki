# Events.ConsoleClosing Event
 

Occurs when the user closes the console application window.

**Namespace:**&nbsp;<a href="N_GSF_Console">GSF.Console</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static event <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="http://msdn2.microsoft.com/en-us/library/9ws52wzb" target="_blank">CancelEventArgs</a>> ConsoleClosing
```

**VB**<br />
``` VB
Public Shared Event ConsoleClosing As <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/9ws52wzb" target="_blank">CancelEventArgs</a>)
```

**C++**<br />
``` C++
public:
static  event <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="http://msdn2.microsoft.com/en-us/library/9ws52wzb" target="_blank">CancelEventArgs</a>^>^ ConsoleClosing {
	void add (<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="http://msdn2.microsoft.com/en-us/library/9ws52wzb" target="_blank">CancelEventArgs</a>^>^ value);
	void remove (<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="http://msdn2.microsoft.com/en-us/library/9ws52wzb" target="_blank">CancelEventArgs</a>^>^ value);
}
```

**F#**<br />
``` F#
member ConsoleClosing : IEvent<<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="http://msdn2.microsoft.com/en-us/library/9ws52wzb" target="_blank">CancelEventArgs</a>>,
    <a href="http://msdn2.microsoft.com/en-us/library/9ws52wzb" target="_blank">CancelEventArgs</a>>

```

**JavaScript**<br />
``` JavaScript
function add_ConsoleClosing(value);
function remove_ConsoleClosing(value);
```


#### Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">System.EventHandler</a>(<a href="http://msdn2.microsoft.com/en-us/library/9ws52wzb" target="_blank">CancelEventArgs</a>)

## Remarks
<a href="M_GSF_Console_Events_EnableRaisingEvents">EnableRaisingEvents()</a> method must be called to enable event publication.

## See Also


#### Reference
<a href="T_GSF_Console_Events">Events Class</a><br /><a href="N_GSF_Console">GSF.Console Namespace</a><br />