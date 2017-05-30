# CommonFrameHeader.FrameType Property 
 

Gets the fundamental frame type of this frame.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_IEC61850_90_5">GSF.PhasorProtocols.IEC61850_90_5</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="T_GSF_PhasorProtocols_FundamentalFrameType">FundamentalFrameType</a> FrameType { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property FrameType As <a href="T_GSF_PhasorProtocols_FundamentalFrameType">FundamentalFrameType</a>
	Get
```

**C++**<br />
``` C++
public:
property <a href="T_GSF_PhasorProtocols_FundamentalFrameType">FundamentalFrameType</a> FrameType {
	<a href="T_GSF_PhasorProtocols_FundamentalFrameType">FundamentalFrameType</a> get ();
}
```

**F#**<br />
``` F#
member FrameType : <a href="T_GSF_PhasorProtocols_FundamentalFrameType">FundamentalFrameType</a> with get

```

**JavaScript**<br />
``` JavaScript
function get_FrameType();

```


#### Property Value
Type: <a href="T_GSF_PhasorProtocols_FundamentalFrameType">FundamentalFrameType</a>

## Remarks
Frames are generally classified as data, configuration or header frames. This returns the general frame classification.

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_IEC61850_90_5_CommonFrameHeader">CommonFrameHeader Class</a><br /><a href="N_GSF_PhasorProtocols_IEC61850_90_5">GSF.PhasorProtocols.IEC61850_90_5 Namespace</a><br />