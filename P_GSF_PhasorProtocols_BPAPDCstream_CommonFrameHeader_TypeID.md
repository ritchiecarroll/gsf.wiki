# CommonFrameHeader.TypeID Property 
 

Gets or sets the BPA PDCstream specific frame type of this frame.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_BPAPDCstream">GSF.PhasorProtocols.BPAPDCstream</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="T_GSF_PhasorProtocols_BPAPDCstream_FrameType">FrameType</a> TypeID { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property TypeID As <a href="T_GSF_PhasorProtocols_BPAPDCstream_FrameType">FrameType</a>
	Get
```

**C++**<br />
``` C++
public:
virtual property <a href="T_GSF_PhasorProtocols_BPAPDCstream_FrameType">FrameType</a> TypeID {
	<a href="T_GSF_PhasorProtocols_BPAPDCstream_FrameType">FrameType</a> get () sealed;
}
```

**F#**<br />
``` F#
abstract TypeID : <a href="T_GSF_PhasorProtocols_BPAPDCstream_FrameType">FrameType</a> with get
override TypeID : <a href="T_GSF_PhasorProtocols_BPAPDCstream_FrameType">FrameType</a> with get
```

**JavaScript**<br />
``` JavaScript
function get_TypeID();

```


#### Property Value
Type: <a href="T_GSF_PhasorProtocols_BPAPDCstream_FrameType">FrameType</a>

#### Implements
<a href="P_GSF_Parsing_ICommonHeader_1_TypeID">ICommonHeader(TTypeIdentifier).TypeID</a><br />

## Remarks

This returns the protocol specific frame classification which uniquely identifies the frame type.

This is the <a href="P_GSF_Parsing_ICommonHeader_1_TypeID">TypeID</a> implementation.


## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_BPAPDCstream_CommonFrameHeader">CommonFrameHeader Class</a><br /><a href="N_GSF_PhasorProtocols_BPAPDCstream">GSF.PhasorProtocols.BPAPDCstream Namespace</a><br />