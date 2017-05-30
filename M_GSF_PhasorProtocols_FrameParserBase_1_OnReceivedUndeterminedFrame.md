# FrameParserBase(*TFrameIdentifier*).OnReceivedUndeterminedFrame Method 
 

Raises the <a href="E_GSF_PhasorProtocols_FrameParserBase_1_ReceivedUndeterminedFrame">ReceivedUndeterminedFrame</a> event.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual void OnReceivedUndeterminedFrame(
	<a href="T_GSF_PhasorProtocols_IChannelFrame">IChannelFrame</a> frame
)
```

**VB**<br />
``` VB
Protected Overridable Sub OnReceivedUndeterminedFrame ( 
	frame As <a href="T_GSF_PhasorProtocols_IChannelFrame">IChannelFrame</a>
)
```

**C++**<br />
``` C++
protected:
virtual void OnReceivedUndeterminedFrame(
	<a href="T_GSF_PhasorProtocols_IChannelFrame">IChannelFrame</a>^ frame
)
```

**F#**<br />
``` F#
abstract OnReceivedUndeterminedFrame : 
        frame : <a href="T_GSF_PhasorProtocols_IChannelFrame">IChannelFrame</a> -> unit 
override OnReceivedUndeterminedFrame : 
        frame : <a href="T_GSF_PhasorProtocols_IChannelFrame">IChannelFrame</a> -> unit 
```

**JavaScript**<br />
``` JavaScript
function OnReceivedUndeterminedFrame(frame);
```


#### Parameters
&nbsp;<dl><dt>frame</dt><dd>Type: <a href="T_GSF_PhasorProtocols_IChannelFrame">GSF.PhasorProtocols.IChannelFrame</a><br /><a href="T_GSF_PhasorProtocols_IChannelFrame">IChannelFrame</a> to send to <a href="E_GSF_PhasorProtocols_FrameParserBase_1_ReceivedUndeterminedFrame">ReceivedUndeterminedFrame</a> event.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_FrameParserBase_1">FrameParserBase(TFrameIdentifier) Class</a><br /><a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />