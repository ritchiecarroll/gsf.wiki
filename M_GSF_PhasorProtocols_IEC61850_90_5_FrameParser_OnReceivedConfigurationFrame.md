# FrameParser.OnReceivedConfigurationFrame Method 
 

Raises the <a href="E_GSF_PhasorProtocols_FrameParserBase_1_ReceivedConfigurationFrame">ReceivedConfigurationFrame</a> event.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_IEC61850_90_5">GSF.PhasorProtocols.IEC61850_90_5</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected override void OnReceivedConfigurationFrame(
	<a href="T_GSF_PhasorProtocols_IConfigurationFrame">IConfigurationFrame</a> frame
)
```

**VB**<br />
``` VB
Protected Overrides Sub OnReceivedConfigurationFrame ( 
	frame As <a href="T_GSF_PhasorProtocols_IConfigurationFrame">IConfigurationFrame</a>
)
```

**C++**<br />
``` C++
protected:
virtual void OnReceivedConfigurationFrame(
	<a href="T_GSF_PhasorProtocols_IConfigurationFrame">IConfigurationFrame</a>^ frame
) override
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
<a href="T_GSF_PhasorProtocols_IEC61850_90_5_FrameParser">FrameParser Class</a><br /><a href="N_GSF_PhasorProtocols_IEC61850_90_5">GSF.PhasorProtocols.IEC61850_90_5 Namespace</a><br />