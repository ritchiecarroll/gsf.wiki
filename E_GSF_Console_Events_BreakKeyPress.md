# Events.BreakKeyPress Event
 

Occurs when CTRL+BREAK signal is received from keyboard input.

**Namespace:**&nbsp;<a href="N_GSF_Console">GSF.Console</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static event <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="http://msdn2.microsoft.com/en-us/library/9ws52wzb" target="_blank">CancelEventArgs</a>> BreakKeyPress
```

**VB**<br />
``` VB
Public Shared Event BreakKeyPress As <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/9ws52wzb" target="_blank">CancelEventArgs</a>)
```

**C++**<br />
``` C++
public:
static  event <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="http://msdn2.microsoft.com/en-us/library/9ws52wzb" target="_blank">CancelEventArgs</a>^>^ BreakKeyPress {
	void add (<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="http://msdn2.microsoft.com/en-us/library/9ws52wzb" target="_blank">CancelEventArgs</a>^>^ value);
	void remove (<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="http://msdn2.microsoft.com/en-us/library/9ws52wzb" target="_blank">CancelEventArgs</a>^>^ value);
}
```

**F#**<br />
``` F#
member BreakKeyPress : IEvent<<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="http://msdn2.microsoft.com/en-us/library/9ws52wzb" target="_blank">CancelEventArgs</a>>,
    <a href="http://msdn2.microsoft.com/en-us/library/9ws52wzb" target="_blank">CancelEventArgs</a>>

```

**JavaScript**<br />
``` JavaScript
function add_BreakKeyPress(value);
function remove_BreakKeyPress(value);
```


#### Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">System.EventHandler</a>(<a href="http://msdn2.microsoft.com/en-us/library/9ws52wzb" target="_blank">CancelEventArgs</a>)

## Remarks
<a href="M_GSF_Console_Events_EnableRaisingEvents">EnableRaisingEvents()</a> method must be called to enable event publication.

## See Also


#### Reference
<a href="T_GSF_Console_Events">Events Class</a><br /><a href="N_GSF_Console">GSF.Console Namespace</a><br />