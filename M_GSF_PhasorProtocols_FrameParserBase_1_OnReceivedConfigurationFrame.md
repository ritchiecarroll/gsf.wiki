# FrameParserBase(*TFrameIdentifier*).OnReceivedConfigurationFrame Method 
 

Raises the <a href="E_GSF_PhasorProtocols_FrameParserBase_1_ReceivedConfigurationFrame">ReceivedConfigurationFrame</a> event.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual void OnReceivedConfigurationFrame(
	<a href="T_GSF_PhasorProtocols_IConfigurationFrame">IConfigurationFrame</a> frame
)
```

**VB**<br />
``` VB
Protected Overridable Sub OnReceivedConfigurationFrame ( 
	frame As <a href="T_GSF_PhasorProtocols_IConfigurationFrame">IConfigurationFrame</a>
)
```

**C++**<br />
``` C++
protected:
virtual void OnReceivedConfigurationFrame(
	<a href="T_GSF_PhasorProtocols_IConfigurationFrame">IConfigurationFrame</a>^ frame
)
```

**F#**<br />
``` F#
abstract OnReceivedConfigurationFrame : 
        frame : <a href="T_GSF_PhasorProtocols_IConfigurationFrame">IConfigurationFrame</a> -> unit 
override OnReceivedConfigurationFrame : 
        frame : <a href="T_GSF_PhasorProtocols_IConfigurationFrame">IConfigurationFrame</a> -> unit 
```

**JavaScript**<br />
``` JavaScript
function OnReceivedConfigurationFrame(frame);
```


#### Parameters
&nbsp;<dl><dt>frame</dt><dd>Type: <a href="T_GSF_PhasorProtocols_IConfigurationFrame">GSF.PhasorProtocols.IConfigurationFrame</a><br /><a href="T_GSF_PhasorProtocols_IConfigurationFrame">IConfigurationFrame</a> to send to <a href="E_GSF_PhasorProtocols_FrameParserBase_1_ReceivedConfigurationFrame">ReceivedConfigurationFrame</a> event.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_FrameParserBase_1">FrameParserBase(TFrameIdentifier) Class</a><br /><a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />