# FrameParser.ReceivedConfigurationFrame Event
 

Occurs when a SEL Fast Message <a href="P_GSF_PhasorProtocols_SelFastMessage_FrameParser_ConfigurationFrame">ConfigurationFrame</a> has been received.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_SelFastMessage">GSF.PhasorProtocols.SelFastMessage</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public event <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_PhasorProtocols_SelFastMessage_ConfigurationFrame">ConfigurationFrame</a>>> ReceivedConfigurationFrame
```

**VB**<br />
``` VB
Public Event ReceivedConfigurationFrame As <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a>(Of <a href="T_GSF_EventArgs_1">EventArgs</a>(Of <a href="T_GSF_PhasorProtocols_SelFastMessage_ConfigurationFrame">ConfigurationFrame</a>))
```

**C++**<br />
``` C++
public:
 event <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_PhasorProtocols_SelFastMessage_ConfigurationFrame">ConfigurationFrame</a>^>^>^ ReceivedConfigurationFrame {
	void add (<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_PhasorProtocols_SelFastMessage_ConfigurationFrame">ConfigurationFrame</a>^>^>^ value);
	void remove (<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_PhasorProtocols_SelFastMessage_ConfigurationFrame">ConfigurationFrame</a>^>^>^ value);
}
```

**F#**<br />
``` F#
member ReceivedConfigurationFrame : IEvent<<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_PhasorProtocols_SelFastMessage_ConfigurationFrame">ConfigurationFrame</a>>>,
    <a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_PhasorProtocols_SelFastMessage_ConfigurationFrame">ConfigurationFrame</a>>>

```

**JavaScript**<br />
``` JavaScript
function add_ReceivedConfigurationFrame(value);
function remove_ReceivedConfigurationFrame(value);
```


#### Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">System.EventHandler</a>(<a href="T_GSF_EventArgs_1">EventArgs</a>(<a href="T_GSF_PhasorProtocols_SelFastMessage_ConfigurationFrame">ConfigurationFrame</a>))

## Remarks
<a href="F_GSF_EventArgs_1_Argument">Argument</a> is the <a href="P_GSF_PhasorProtocols_SelFastMessage_FrameParser_ConfigurationFrame">ConfigurationFrame</a> that was received.

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_SelFastMessage_FrameParser">FrameParser Class</a><br /><a href="N_GSF_PhasorProtocols_SelFastMessage">GSF.PhasorProtocols.SelFastMessage Namespace</a><br />