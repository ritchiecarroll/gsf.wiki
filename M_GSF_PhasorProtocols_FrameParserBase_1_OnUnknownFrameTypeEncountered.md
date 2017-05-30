# FrameParserBase(*TFrameIdentifier*).OnUnknownFrameTypeEncountered Method 
 

Handles unknown frame types.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual void OnUnknownFrameTypeEncountered(
	TFrameIdentifier frameType
)
```

**VB**<br />
``` VB
Protected Overridable Sub OnUnknownFrameTypeEncountered ( 
	frameType As TFrameIdentifier
)
```

**C++**<br />
``` C++
protected:
virtual void OnUnknownFrameTypeEncountered(
	TFrameIdentifier frameType
)
```

**F#**<br />
``` F#
abstract OnUnknownFrameTypeEncountered : 
        frameType : 'TFrameIdentifier -> unit 
override OnUnknownFrameTypeEncountered : 
        frameType : 'TFrameIdentifier -> unit 
```

**JavaScript**<br />
``` JavaScript
function OnUnknownFrameTypeEncountered(frameType);
```


#### Parameters
&nbsp;<dl><dt>frameType</dt><dd>Type: <a href="T_GSF_PhasorProtocols_FrameParserBase_1">*TFrameIdentifier*</a><br />Unknown frame ID.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_FrameParserBase_1">FrameParserBase(TFrameIdentifier) Class</a><br /><a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />