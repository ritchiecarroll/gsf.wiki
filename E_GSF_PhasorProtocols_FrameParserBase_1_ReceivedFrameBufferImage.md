# FrameParserBase(*TFrameIdentifier*).ReceivedFrameBufferImage Event
 

Occurs when a frame image has been received, event includes buffer.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public event <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_4">EventArgs</a><<a href="T_GSF_PhasorProtocols_FundamentalFrameType">FundamentalFrameType</a>, <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[], <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>, <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>>> ReceivedFrameBufferImage
```

**VB**<br />
``` VB
Public Event ReceivedFrameBufferImage As <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a>(Of <a href="T_GSF_EventArgs_4">EventArgs</a>(Of <a href="T_GSF_PhasorProtocols_FundamentalFrameType">FundamentalFrameType</a>, <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>(), <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>, <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>))
```

**C++**<br />
``` C++
public:
virtual  event <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_4">EventArgs</a><<a href="T_GSF_PhasorProtocols_FundamentalFrameType">FundamentalFrameType</a>, array<<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a>>^, <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>, <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>>^>^ ReceivedFrameBufferImage {
	void add (<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_4">EventArgs</a><<a href="T_GSF_PhasorProtocols_FundamentalFrameType">FundamentalFrameType</a>, array<<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a>>^, <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>, <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>>^>^ value);
	void remove (<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_4">EventArgs</a><<a href="T_GSF_PhasorProtocols_FundamentalFrameType">FundamentalFrameType</a>, array<<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a>>^, <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>, <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>>^>^ value);
}
```

**F#**<br />
``` F#
abstract ReceivedFrameBufferImage : IEvent<<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_4">EventArgs</a><<a href="T_GSF_PhasorProtocols_FundamentalFrameType">FundamentalFrameType</a>, <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[], <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>, <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>>>,
    <a href="T_GSF_EventArgs_4">EventArgs</a><<a href="T_GSF_PhasorProtocols_FundamentalFrameType">FundamentalFrameType</a>, <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[], <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>, <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>>>
override ReceivedFrameBufferImage : IEvent<<a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">EventHandler</a><<a href="T_GSF_EventArgs_4">EventArgs</a><<a href="T_GSF_PhasorProtocols_FundamentalFrameType">FundamentalFrameType</a>, <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[], <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>, <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>>>,
    <a href="T_GSF_EventArgs_4">EventArgs</a><<a href="T_GSF_PhasorProtocols_FundamentalFrameType">FundamentalFrameType</a>, <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[], <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>, <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>>>
```

**JavaScript**<br />
``` JavaScript
function add_ReceivedFrameBufferImage(value);
function remove_ReceivedFrameBufferImage(value);
```


#### Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/db0etb8x" target="_blank">System.EventHandler</a>(<a href="T_GSF_EventArgs_4">EventArgs</a>(<a href="T_GSF_PhasorProtocols_FundamentalFrameType">FundamentalFrameType</a>, <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>[], <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>, <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>))

#### Implements
<a href="E_GSF_PhasorProtocols_IFrameParser_ReceivedFrameBufferImage">IFrameParser.ReceivedFrameBufferImage</a><br />

## Remarks

<a href="F_GSF_EventArgs_4_Argument1">Argument1</a> is the <a href="T_GSF_PhasorProtocols_FundamentalFrameType">FundamentalFrameType</a> of the frame buffer image that was received.<br /><a href="F_GSF_EventArgs_4_Argument2">Argument2</a> is the buffer that contains the frame image that was received.<br /><a href="F_GSF_EventArgs_4_Argument3">Argument3</a> is the offset into the buffer that contains the frame image that was received.<br /><a href="F_GSF_EventArgs_4_Argument4">Argument4</a> is the length of data in the buffer that contains the frame image that was received.

Consumers should use the more efficient <a href="E_GSF_PhasorProtocols_FrameParserBase_1_ReceivedFrameImage">ReceivedFrameImage</a> event if the buffer is not needed.


## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_FrameParserBase_1">FrameParserBase(TFrameIdentifier) Class</a><br /><a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />