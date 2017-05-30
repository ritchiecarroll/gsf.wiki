# FrameParser.OnUnknownFrameTypeEncountered Method 
 

Handles unknown frame types.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_IEEEC37_118">GSF.PhasorProtocols.IEEEC37_118</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected override void OnUnknownFrameTypeEncountered(
	<a href="T_GSF_PhasorProtocols_IEEEC37_118_FrameType">FrameType</a> frameType
)
```

**VB**<br />
``` VB
Protected Overrides Sub OnUnknownFrameTypeEncountered ( 
	frameType As <a href="T_GSF_PhasorProtocols_IEEEC37_118_FrameType">FrameType</a>
)
```

**C++**<br />
``` C++
protected:
virtual void OnUnknownFrameTypeEncountered(
	<a href="T_GSF_PhasorProtocols_IEEEC37_118_FrameType">FrameType</a> frameType
) override
```

**F#**<br />
``` F#
abstract OnUnknownFrameTypeEncountered : 
        frameType : <a href="T_GSF_PhasorProtocols_IEEEC37_118_FrameType">FrameType</a> -> unit 
override OnUnknownFrameTypeEncountered : 
        frameType : <a href="T_GSF_PhasorProtocols_IEEEC37_118_FrameType">FrameType</a> -> unit 
```

**JavaScript**<br />
``` JavaScript
function OnUnknownFrameTypeEncountered(frameType);
```


#### Parameters
&nbsp;<dl><dt>frameType</dt><dd>Type: <a href="T_GSF_PhasorProtocols_IEEEC37_118_FrameType">GSF.PhasorProtocols.IEEEC37_118.FrameType</a><br />Unknown frame ID.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_IEEEC37_118_FrameParser">FrameParser Class</a><br /><a href="N_GSF_PhasorProtocols_IEEEC37_118">GSF.PhasorProtocols.IEEEC37_118 Namespace</a><br />