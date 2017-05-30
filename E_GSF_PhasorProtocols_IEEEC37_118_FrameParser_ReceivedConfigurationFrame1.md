# FrameParser.ReceivedConfigurationFrame1 Event
 

Occurs when an IEEE C37.118 <a href="T_GSF_PhasorProtocols_IEEEC37_118_ConfigurationFrame1">ConfigurationFrame1</a> has been received.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_IEEEC37_118">GSF.PhasorProtocols.IEEEC37_118</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public event <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_PhasorProtocols_IEEEC37_118_ConfigurationFrame1">ConfigurationFrame1</a>>> ReceivedConfigurationFrame1
```

**VB**<br />
``` VB
Public Event ReceivedConfigurationFrame1 As <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a>(Of <a href="T_GSF_EventArgs_1">EventArgs</a>(Of <a href="T_GSF_PhasorProtocols_IEEEC37_118_ConfigurationFrame1">ConfigurationFrame1</a>))
```

**C++**<br />
``` C++
public:
 event <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_PhasorProtocols_IEEEC37_118_ConfigurationFrame1">ConfigurationFrame1</a>^>^>^ ReceivedConfigurationFrame1 {
	void add (<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_PhasorProtocols_IEEEC37_118_ConfigurationFrame1">ConfigurationFrame1</a>^>^>^ value);
	void remove (<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_PhasorProtocols_IEEEC37_118_ConfigurationFrame1">ConfigurationFrame1</a>^>^>^ value);
}
```

**F#**<br />
``` F#
member ReceivedConfigurationFrame1 : IEvent<<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_PhasorProtocols_IEEEC37_118_ConfigurationFrame1">ConfigurationFrame1</a>>>,
    <a href="T_GSF_EventArgs_1">EventArgs</a><<a href="T_GSF_PhasorProtocols_IEEEC37_118_ConfigurationFrame1">ConfigurationFrame1</a>>>

```

**JavaScript**<br />
``` JavaScript
function add_ReceivedConfigurationFrame1(value);
function remove_ReceivedConfigurationFrame1(value);
```


#### Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">System.EventHandler</a>(<a href="T_GSF_EventArgs_1">EventArgs</a>(<a href="T_GSF_PhasorProtocols_IEEEC37_118_ConfigurationFrame1">ConfigurationFrame1</a>))

## Remarks
<a href="F_GSF_EventArgs_1_Argument">Argument</a> is the <a href="T_GSF_PhasorProtocols_IEEEC37_118_ConfigurationFrame1">ConfigurationFrame1</a> that was received.

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_IEEEC37_118_FrameParser">FrameParser Class</a><br /><a href="N_GSF_PhasorProtocols_IEEEC37_118">GSF.PhasorProtocols.IEEEC37_118 Namespace</a><br />