# CommonFrameHeader.TypeID Property 
 

Gets or sets the IEC 61850-90-5 specific frame type of this frame.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_IEC61850_90_5">GSF.PhasorProtocols.IEC61850_90_5</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="T_GSF_PhasorProtocols_IEC61850_90_5_FrameType">FrameType</a> TypeID { get; set; }
```

**VB**<br />
``` VB
Public Property TypeID As <a href="T_GSF_PhasorProtocols_IEC61850_90_5_FrameType">FrameType</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
virtual property <a href="T_GSF_PhasorProtocols_IEC61850_90_5_FrameType">FrameType</a> TypeID {
	<a href="T_GSF_PhasorProtocols_IEC61850_90_5_FrameType">FrameType</a> get () sealed;
	void set (<a href="T_GSF_PhasorProtocols_IEC61850_90_5_FrameType">FrameType</a> value) sealed;
}
```

**F#**<br />
``` F#
abstract TypeID : <a href="T_GSF_PhasorProtocols_IEC61850_90_5_FrameType">FrameType</a> with get, set
override TypeID : <a href="T_GSF_PhasorProtocols_IEC61850_90_5_FrameType">FrameType</a> with get, set
```

**JavaScript**<br />
``` JavaScript
function get_TypeID();
function set_TypeID(value);
```


#### Property Value
Type: <a href="T_GSF_PhasorProtocols_IEC61850_90_5_FrameType">FrameType</a>

#### Implements
<a href="P_GSF_Parsing_ICommonHeader_1_TypeID">ICommonHeader(TTypeIdentifier).TypeID</a><br />

## Remarks

This returns the protocol specific frame classification which uniquely identifies the frame type.

This is the <a href="P_GSF_Parsing_ICommonHeader_1_TypeID">TypeID</a> implementation.


## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_IEC61850_90_5_CommonFrameHeader">CommonFrameHeader Class</a><br /><a href="N_GSF_PhasorProtocols_IEC61850_90_5">GSF.PhasorProtocols.IEC61850_90_5 Namespace</a><br />