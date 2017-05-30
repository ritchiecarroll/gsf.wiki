# FrameParser.OnReceivedChannelFrame Method 
 

Casts the parsed <a href="T_GSF_PhasorProtocols_IChannelFrame">IChannelFrame</a> to its specific implementation (i.e., <a href="T_GSF_PhasorProtocols_IEEEC37_118_DataFrame">DataFrame</a>, <a href="P_GSF_PhasorProtocols_IEEEC37_118_FrameParser_ConfigurationFrame">ConfigurationFrame</a>, <a href="T_GSF_PhasorProtocols_IEEEC37_118_CommandFrame">CommandFrame</a> or <a href="T_GSF_PhasorProtocols_IEEEC37_118_HeaderFrame">HeaderFrame</a>).

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_IEEEC37_118">GSF.PhasorProtocols.IEEEC37_118</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected override void OnReceivedChannelFrame(
	<a href="T_GSF_PhasorProtocols_IChannelFrame">IChannelFrame</a> frame
)
```

**VB**<br />
``` VB
Protected Overrides Sub OnReceivedChannelFrame ( 
	frame As <a href="T_GSF_PhasorProtocols_IChannelFrame">IChannelFrame</a>
)
```

**C++**<br />
``` C++
protected:
virtual void OnReceivedChannelFrame(
	<a href="T_GSF_PhasorProtocols_IChannelFrame">IChannelFrame</a>^ frame
) override
```

**F#**<br />
``` F#
abstract OnReceivedChannelFrame : 
        frame : <a href="T_GSF_PhasorProtocols_IChannelFrame">IChannelFrame</a> -> unit 
override OnReceivedChannelFrame : 
        frame : <a href="T_GSF_PhasorProtocols_IChannelFrame">IChannelFrame</a> -> unit 
```

**JavaScript**<br />
``` JavaScript
function OnReceivedChannelFrame(frame);
```


#### Parameters
&nbsp;<dl><dt>frame</dt><dd>Type: <a href="T_GSF_PhasorProtocols_IChannelFrame">GSF.PhasorProtocols.IChannelFrame</a><br /><a href="T_GSF_PhasorProtocols_IChannelFrame">IChannelFrame</a> that was parsed by <a href="T_GSF_Parsing_FrameImageParserBase_2">FrameImageParserBase(TTypeIdentifier, TOutputType)</a> that implements protocol specific common frame header interface.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_IEEEC37_118_FrameParser">FrameParser Class</a><br /><a href="N_GSF_PhasorProtocols_IEEEC37_118">GSF.PhasorProtocols.IEEEC37_118 Namespace</a><br />