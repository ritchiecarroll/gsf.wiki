# MultiProtocolFrameParser.SentCommandFrame Event
 

Occurs when a <a href="T_GSF_PhasorProtocols_ICommandFrame">ICommandFrame</a> is sent to a device.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public event <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_PhasorProtocols_ICommandFrame">ICommandFrame</a>>> SentCommandFrame
```

**VB**<br />
``` VB
Public Event SentCommandFrame As <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a>(Of <a href="T_GSF_EventArgs_1">EventArgs</a>(Of <a href="T_GSF_PhasorProtocols_ICommandFrame">ICommandFrame</a>))
```

**C++**<br />
``` C++
public:
 event <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_PhasorProtocols_ICommandFrame">ICommandFrame</a>^>^>^ SentCommandFrame {
	void add (<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_PhasorProtocols_ICommandFrame">ICommandFrame</a>^>^>^ value);
	void remove (<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_PhasorProtocols_ICommandFrame">ICommandFrame</a>^>^>^ value);
}
```

**F#**<br />
``` F#
member SentCommandFrame : IEvent<<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_PhasorProtocols_ICommandFrame">ICommandFrame</a>>>,
    <a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_PhasorProtocols_ICommandFrame">ICommandFrame</a>>>

```

**JavaScript**<br />
``` JavaScript
function add_SentCommandFrame(value);
function remove_SentCommandFrame(value);
```


#### Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">System.EventHandler</a>(<a href="T_GSF_EventArgs_1">EventArgs</a>(<a href="T_GSF_PhasorProtocols_ICommandFrame">ICommandFrame</a>))

## Remarks
<a href="F_GSF_EventArgs_1_Argument">Argument</a> is a reference to the <a href="T_GSF_PhasorProtocols_ICommandFrame">ICommandFrame</a> that was sent to the device.

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_MultiProtocolFrameParser">MultiProtocolFrameParser Class</a><br /><a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />