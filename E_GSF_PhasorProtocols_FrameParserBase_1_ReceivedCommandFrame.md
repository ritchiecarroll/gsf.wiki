# FrameParserBase(*TFrameIdentifier*).ReceivedCommandFrame Event
 

Occurs when a <a href="T_GSF_PhasorProtocols_ICommandFrame">ICommandFrame</a> has been received.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public event <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_PhasorProtocols_ICommandFrame">ICommandFrame</a>>> ReceivedCommandFrame
```

**VB**<br />
``` VB
Public Event ReceivedCommandFrame As <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a>(Of <a href="T_GSF_EventArgs_1">EventArgs</a>(Of <a href="T_GSF_PhasorProtocols_ICommandFrame">ICommandFrame</a>))
```

**C++**<br />
``` C++
public:
virtual  event <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_PhasorProtocols_ICommandFrame">ICommandFrame</a>^>^>^ ReceivedCommandFrame {
	void add (<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_PhasorProtocols_ICommandFrame">ICommandFrame</a>^>^>^ value);
	void remove (<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_PhasorProtocols_ICommandFrame">ICommandFrame</a>^>^>^ value);
}
```

**F#**<br />
``` F#
abstract ReceivedCommandFrame : IEvent<<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_PhasorProtocols_ICommandFrame">ICommandFrame</a>>>,
    <a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_PhasorProtocols_ICommandFrame">ICommandFrame</a>>>
override ReceivedCommandFrame : IEvent<<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_PhasorProtocols_ICommandFrame">ICommandFrame</a>>>,
    <a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_PhasorProtocols_ICommandFrame">ICommandFrame</a>>>
```

**JavaScript**<br />
``` JavaScript
function add_ReceivedCommandFrame(value);
function remove_ReceivedCommandFrame(value);
```


#### Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">System.EventHandler</a>(<a href="T_GSF_EventArgs_1">EventArgs</a>(<a href="T_GSF_PhasorProtocols_ICommandFrame">ICommandFrame</a>))

#### Implements
<a href="E_GSF_PhasorProtocols_IFrameParser_ReceivedCommandFrame">IFrameParser.ReceivedCommandFrame</a><br />

## Remarks
<a href="F_GSF_EventArgs_1_Argument">Argument</a> is the <a href="T_GSF_PhasorProtocols_ICommandFrame">ICommandFrame</a> that was received. 
Command frames are normally sent, not received, but there is nothing that prevents this.


## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_FrameParserBase_1">FrameParserBase(TFrameIdentifier) Class</a><br /><a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />