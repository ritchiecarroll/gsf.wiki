# FrameParserBase(*TFrameIdentifier*).OnReceivedCommandFrame Method 
 

Raises the <a href="E_GSF_PhasorProtocols_FrameParserBase_1_ReceivedCommandFrame">ReceivedCommandFrame</a> event.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual void OnReceivedCommandFrame(
	<a href="T_GSF_PhasorProtocols_ICommandFrame">ICommandFrame</a> frame
)
```

**VB**<br />
``` VB
Protected Overridable Sub OnReceivedCommandFrame ( 
	frame As <a href="T_GSF_PhasorProtocols_ICommandFrame">ICommandFrame</a>
)
```

**C++**<br />
``` C++
protected:
virtual void OnReceivedCommandFrame(
	<a href="T_GSF_PhasorProtocols_ICommandFrame">ICommandFrame</a>^ frame
)
```

**F#**<br />
``` F#
abstract OnReceivedCommandFrame : 
        frame : <a href="T_GSF_PhasorProtocols_ICommandFrame">ICommandFrame</a> -> unit 
override OnReceivedCommandFrame : 
        frame : <a href="T_GSF_PhasorProtocols_ICommandFrame">ICommandFrame</a> -> unit 
```

**JavaScript**<br />
``` JavaScript
function OnReceivedCommandFrame(frame);
```


#### Parameters
&nbsp;<dl><dt>frame</dt><dd>Type: <a href="T_GSF_PhasorProtocols_ICommandFrame">GSF.PhasorProtocols.ICommandFrame</a><br /><a href="T_GSF_PhasorProtocols_ICommandFrame">ICommandFrame</a> to send to <a href="E_GSF_PhasorProtocols_FrameParserBase_1_ReceivedCommandFrame">ReceivedCommandFrame</a> event.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_FrameParserBase_1">FrameParserBase(TFrameIdentifier) Class</a><br /><a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />