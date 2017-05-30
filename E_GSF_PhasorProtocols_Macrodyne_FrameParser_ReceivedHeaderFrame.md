# FrameParser.ReceivedHeaderFrame Event
 

Occurs when a Macrodyne <a href="T_GSF_PhasorProtocols_Macrodyne_HeaderFrame">HeaderFrame</a> that contains the UnitID (i.e., station name) has been received.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_Macrodyne">GSF.PhasorProtocols.Macrodyne</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public event <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_PhasorProtocols_Macrodyne_HeaderFrame">HeaderFrame</a>>> ReceivedHeaderFrame
```

**VB**<br />
``` VB
Public Event ReceivedHeaderFrame As <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a>(Of <a href="T_GSF_EventArgs_1">EventArgs</a>(Of <a href="T_GSF_PhasorProtocols_Macrodyne_HeaderFrame">HeaderFrame</a>))
```

**C++**<br />
``` C++
public:
 event <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_PhasorProtocols_Macrodyne_HeaderFrame">HeaderFrame</a>^>^>^ ReceivedHeaderFrame {
	void add (<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_PhasorProtocols_Macrodyne_HeaderFrame">HeaderFrame</a>^>^>^ value);
	void remove (<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_PhasorProtocols_Macrodyne_HeaderFrame">HeaderFrame</a>^>^>^ value);
}
```

**F#**<br />
``` F#
member ReceivedHeaderFrame : IEvent<<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_PhasorProtocols_Macrodyne_HeaderFrame">HeaderFrame</a>>>,
    <a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_PhasorProtocols_Macrodyne_HeaderFrame">HeaderFrame</a>>>

```

**JavaScript**<br />
``` JavaScript
function add_ReceivedHeaderFrame(value);
function remove_ReceivedHeaderFrame(value);
```


#### Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">System.EventHandler</a>(<a href="T_GSF_EventArgs_1">EventArgs</a>(<a href="T_GSF_PhasorProtocols_Macrodyne_HeaderFrame">HeaderFrame</a>))

## Remarks
<a href="F_GSF_EventArgs_1_Argument">Argument</a> is the <a href="T_GSF_PhasorProtocols_Macrodyne_HeaderFrame">HeaderFrame</a> that was received.

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_Macrodyne_FrameParser">FrameParser Class</a><br /><a href="N_GSF_PhasorProtocols_Macrodyne">GSF.PhasorProtocols.Macrodyne Namespace</a><br />