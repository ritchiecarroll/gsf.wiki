# FrameParserBase(*TFrameIdentifier*).ReceivedDataFrame Event
 

Occurs when a <a href="T_GSF_PhasorProtocols_IDataFrame">IDataFrame</a> has been received.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public event <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_PhasorProtocols_IDataFrame">IDataFrame</a>>> ReceivedDataFrame
```

**VB**<br />
``` VB
Public Event ReceivedDataFrame As <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a>(Of <a href="T_GSF_EventArgs_1">EventArgs</a>(Of <a href="T_GSF_PhasorProtocols_IDataFrame">IDataFrame</a>))
```

**C++**<br />
``` C++
public:
virtual  event <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_PhasorProtocols_IDataFrame">IDataFrame</a>^>^>^ ReceivedDataFrame {
	void add (<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_PhasorProtocols_IDataFrame">IDataFrame</a>^>^>^ value);
	void remove (<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_PhasorProtocols_IDataFrame">IDataFrame</a>^>^>^ value);
}
```

**F#**<br />
``` F#
abstract ReceivedDataFrame : IEvent<<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_PhasorProtocols_IDataFrame">IDataFrame</a>>>,
    <a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_PhasorProtocols_IDataFrame">IDataFrame</a>>>
override ReceivedDataFrame : IEvent<<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_PhasorProtocols_IDataFrame">IDataFrame</a>>>,
    <a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_PhasorProtocols_IDataFrame">IDataFrame</a>>>
```

**JavaScript**<br />
``` JavaScript
function add_ReceivedDataFrame(value);
function remove_ReceivedDataFrame(value);
```


#### Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">System.EventHandler</a>(<a href="T_GSF_EventArgs_1">EventArgs</a>(<a href="T_GSF_PhasorProtocols_IDataFrame">IDataFrame</a>))

#### Implements
<a href="E_GSF_PhasorProtocols_IFrameParser_ReceivedDataFrame">IFrameParser.ReceivedDataFrame</a><br />

## Remarks
<a href="F_GSF_EventArgs_1_Argument">Argument</a> is the <a href="T_GSF_PhasorProtocols_IDataFrame">IDataFrame</a> that was received.

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_FrameParserBase_1">FrameParserBase(TFrameIdentifier) Class</a><br /><a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />