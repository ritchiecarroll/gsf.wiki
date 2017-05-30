# FrameParserBase(*TFrameIdentifier*).OnReceivedHeaderFrame Method 
 

Raises the <a href="E_GSF_PhasorProtocols_FrameParserBase_1_ReceivedHeaderFrame">ReceivedHeaderFrame</a> event.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual void OnReceivedHeaderFrame(
	<a href="T_GSF_PhasorProtocols_IHeaderFrame">IHeaderFrame</a> frame
)
```

**VB**<br />
``` VB
Protected Overridable Sub OnReceivedHeaderFrame ( 
	frame As <a href="T_GSF_PhasorProtocols_IHeaderFrame">IHeaderFrame</a>
)
```

**C++**<br />
``` C++
protected:
virtual void OnReceivedHeaderFrame(
	<a href="T_GSF_PhasorProtocols_IHeaderFrame">IHeaderFrame</a>^ frame
)
```

**F#**<br />
``` F#
abstract OnReceivedHeaderFrame : 
        frame : <a href="T_GSF_PhasorProtocols_IHeaderFrame">IHeaderFrame</a> -> unit 
override OnReceivedHeaderFrame : 
        frame : <a href="T_GSF_PhasorProtocols_IHeaderFrame">IHeaderFrame</a> -> unit 
```

**JavaScript**<br />
``` JavaScript
function OnReceivedHeaderFrame(frame);
```


#### Parameters
&nbsp;<dl><dt>frame</dt><dd>Type: <a href="T_GSF_PhasorProtocols_IHeaderFrame">GSF.PhasorProtocols.IHeaderFrame</a><br /><a href="T_GSF_PhasorProtocols_IHeaderFrame">IHeaderFrame</a> to send to <a href="E_GSF_PhasorProtocols_FrameParserBase_1_ReceivedHeaderFrame">ReceivedHeaderFrame</a> event.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_FrameParserBase_1">FrameParserBase(TFrameIdentifier) Class</a><br /><a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />