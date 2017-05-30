# Events Class
 

Defines a set of consumable events that can be raised by a console application.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.Console.Events<br />
**Namespace:**&nbsp;<a href="N_GSF_Console">GSF.Console</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static class Events
```

**VB**<br />
``` VB
Public NotInheritable Class Events
```

**C++**<br />
``` C++
public ref class Events abstract sealed
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
[<SealedAttribute>]
type Events =  class end
```

**JavaScript**<br />
``` JavaScript
GSF.Console.Events = function();

Type.createClass(
	'GSF.Console.Events');
```

The Events type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Console_Events_DisableRaisingEvents">DisableRaisingEvents</a></td><td>
Enables the raising of console application Events.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Console_Events_EnableRaisingEvents">EnableRaisingEvents</a></td><td>
Enables the raising of console application Events. Prior to calling this method, handlers must be defined for the Events raised by a console application.</td></tr></table>&nbsp;
<a href="#events-class">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")![Static member](media/static.gif "Static member")</td><td><a href="E_GSF_Console_Events_BreakKeyPress">BreakKeyPress</a></td><td>
Occurs when CTRL+BREAK signal is received from keyboard input.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")![Static member](media/static.gif "Static member")</td><td><a href="E_GSF_Console_Events_CancelKeyPress">CancelKeyPress</a></td><td>
Occurs when CTRL+C signal is received from keyboard input.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")![Static member](media/static.gif "Static member")</td><td><a href="E_GSF_Console_Events_ConsoleClosing">ConsoleClosing</a></td><td>
Occurs when the user closes the console application window.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")![Static member](media/static.gif "Static member")</td><td><a href="E_GSF_Console_Events_SystemShutdown">SystemShutdown</a></td><td>
Occurs when the system is shutting down.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")![Static member](media/static.gif "Static member")</td><td><a href="E_GSF_Console_Events_UserLoggingOff">UserLoggingOff</a></td><td>
Occurs when the user is logging off.</td></tr></table>&nbsp;
<a href="#events-class">Back to Top</a>

## Remarks
Note that no events will be raised by this class when running under Mono deployments, the class remains available in the Mono build as a stub to allow existing code to still compile and run.

## Examples
This example shows how to subscribe to console application events: 
```
using System;
using GSF.Console;

class Program
{
    static void Main(string[] args)
    {
        // Subscribe to console events.
        Events.CancelKeyPress += Events_CancelKeyPress;
        Events.ConsoleClosing += Events_ConsoleClosing;
        Events.EnableRaisingEvents();

        Console.ReadLine();
    }

    static void Events_CancelKeyPress(object sender, System.ComponentModel.CancelEventArgs e)
    {
        // Abort processing.
    }

    static void Events_ConsoleClosing(object sender, System.ComponentModel.CancelEventArgs e)
    {
        // Put clean-up code.
    }
}
```


## See Also


#### Reference
<a href="N_GSF_Console">GSF.Console Namespace</a><br />