# FrameParserBase(*TFrameIdentifier*).OnReceivedFrameBufferImage Method 
 

Raises the <a href="E_GSF_PhasorProtocols_FrameParserBase_1_ReceivedFrameImage">ReceivedFrameImage</a> and <a href="E_GSF_PhasorProtocols_FrameParserBase_1_ReceivedFrameBufferImage">ReceivedFrameBufferImage</a> event.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual void OnReceivedFrameBufferImage(
	<a href="T_GSF_PhasorProtocols_FundamentalFrameType">FundamentalFrameType</a> frameType,
	<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] buffer,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> offset,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> length
)
```

**VB**<br />
``` VB
Protected Overridable Sub OnReceivedFrameBufferImage ( 
	frameType As <a href="T_GSF_PhasorProtocols_FundamentalFrameType">FundamentalFrameType</a>,
	buffer As <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>(),
	offset As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	length As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
)
```

**C++**<br />
``` C++
protected:
virtual void OnReceivedFrameBufferImage(
	<a href="T_GSF_PhasorProtocols_FundamentalFrameType">FundamentalFrameType</a> frameType, 
	array<<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a>>^ buffer, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> offset, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> length
)
```

**F#**<br />
``` F#
abstract OnReceivedFrameBufferImage : 
        frameType : <a href="T_GSF_PhasorProtocols_FundamentalFrameType">FundamentalFrameType</a> * 
        buffer : <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] * 
        offset : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        length : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> unit 
override OnReceivedFrameBufferImage : 
        frameType : <a href="T_GSF_PhasorProtocols_FundamentalFrameType">FundamentalFrameType</a> * 
        buffer : <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] * 
        offset : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        length : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> unit 
```

**JavaScript**<br />
``` JavaScript
function OnReceivedFrameBufferImage(frameType, buffer, offset, length);
```


#### Parameters
&nbsp;<dl><dt>frameType</dt><dd>Type: <a href="T_GSF_PhasorProtocols_FundamentalFrameType">GSF.PhasorProtocols.FundamentalFrameType</a><br /><a href="T_GSF_PhasorProtocols_FundamentalFrameType">FundamentalFrameType</a> to send to <a href="E_GSF_PhasorProtocols_FrameParserBase_1_ReceivedFrameBufferImage">ReceivedFrameBufferImage</a> event.</dd><dt>buffer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>[]<br />Frame buffer image to send to <a href="E_GSF_PhasorProtocols_FrameParserBase_1_ReceivedFrameBufferImage">ReceivedFrameBufferImage</a> event.</dd><dt>offset</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Offset into frame buffer image to send to <a href="E_GSF_PhasorProtocols_FrameParserBase_1_ReceivedFrameBufferImage">ReceivedFrameBufferImage</a> event.</dd><dt>length</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Length of data in frame buffer image to send to <a href="E_GSF_PhasorProtocols_FrameParserBase_1_ReceivedFrameBufferImage">ReceivedFrameBufferImage</a> event.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_FrameParserBase_1">FrameParserBase(TFrameIdentifier) Class</a><br /><a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />