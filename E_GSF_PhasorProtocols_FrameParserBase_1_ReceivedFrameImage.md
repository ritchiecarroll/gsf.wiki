# FrameParserBase(*TFrameIdentifier*).ReceivedFrameImage Event
 

Occurs when a frame image has been received.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public event <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_2">EventArgs</a><<a href="T_GSF_PhasorProtocols_FundamentalFrameType">FundamentalFrameType</a>, <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>>> ReceivedFrameImage
```

**VB**<br />
``` VB
Public Event ReceivedFrameImage As <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a>(Of <a href="T_GSF_EventArgs_2">EventArgs</a>(Of <a href="T_GSF_PhasorProtocols_FundamentalFrameType">FundamentalFrameType</a>, <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>))
```

**C++**<br />
``` C++
public:
virtual  event <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_2">EventArgs</a><<a href="T_GSF_PhasorProtocols_FundamentalFrameType">FundamentalFrameType</a>, <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>>^>^ ReceivedFrameImage {
	void add (<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_2">EventArgs</a><<a href="T_GSF_PhasorProtocols_FundamentalFrameType">FundamentalFrameType</a>, <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>>^>^ value);
	void remove (<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_2">EventArgs</a><<a href="T_GSF_PhasorProtocols_FundamentalFrameType">FundamentalFrameType</a>, <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>>^>^ value);
}
```

**F#**<br />
``` F#
abstract ReceivedFrameImage : IEvent<<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_2">EventArgs</a><<a href="T_GSF_PhasorProtocols_FundamentalFrameType">FundamentalFrameType</a>, <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>>>,
    <a href="T_GSF_EventArgs_2">EventArgs</a><<a href="T_GSF_PhasorProtocols_FundamentalFrameType">FundamentalFrameType</a>, <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>>>
override ReceivedFrameImage : IEvent<<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_2">EventArgs</a><<a href="T_GSF_PhasorProtocols_FundamentalFrameType">FundamentalFrameType</a>, <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>>>,
    <a href="T_GSF_EventArgs_2">EventArgs</a><<a href="T_GSF_PhasorProtocols_FundamentalFrameType">FundamentalFrameType</a>, <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>>>
```

**JavaScript**<br />
``` JavaScript
function add_ReceivedFrameImage(value);
function remove_ReceivedFrameImage(value);
```


#### Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">System.EventHandler</a>(<a href="T_GSF_EventArgs_2">EventArgs</a>(<a href="T_GSF_PhasorProtocols_FundamentalFrameType">FundamentalFrameType</a>, <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>))

#### Implements
<a href="E_GSF_PhasorProtocols_IFrameParser_ReceivedFrameImage">IFrameParser.ReceivedFrameImage</a><br />

## Remarks
<a href="F_GSF_EventArgs_2_Argument1">Argument1</a> is the <a href="T_GSF_PhasorProtocols_FundamentalFrameType">FundamentalFrameType</a> of the frame buffer image that was received.<br /><a href="F_GSF_EventArgs_2_Argument2">Argument2</a> is the length of the frame image that was received.

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_FrameParserBase_1">FrameParserBase(TFrameIdentifier) Class</a><br /><a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />