# FrameParser.OnReceivedHeaderFrame Method 
 

Raises the <a href="E_GSF_PhasorProtocols_FrameParserBase_1_ReceivedHeaderFrame">ReceivedHeaderFrame</a> event.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_IEEE1344">GSF.PhasorProtocols.IEEE1344</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected override void OnReceivedHeaderFrame(
	<a href="T_GSF_PhasorProtocols_IHeaderFrame">IHeaderFrame</a> frame
)
```

**VB**<br />
``` VB
Protected Overrides Sub OnReceivedHeaderFrame ( 
	frame As <a href="T_GSF_PhasorProtocols_IHeaderFrame">IHeaderFrame</a>
)
```

**C++**<br />
``` C++
protected:
virtual void OnReceivedHeaderFrame(
	<a href="T_GSF_PhasorProtocols_IHeaderFrame">IHeaderFrame</a>^ frame
) override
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
<a href="T_GSF_PhasorProtocols_IEEE1344_FrameParser">FrameParser Class</a><br /><a href="N_GSF_PhasorProtocols_IEEE1344">GSF.PhasorProtocols.IEEE1344 Namespace</a><br />