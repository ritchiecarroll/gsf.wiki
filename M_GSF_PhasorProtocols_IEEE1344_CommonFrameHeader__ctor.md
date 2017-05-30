# CommonFrameHeader Constructor (FrameType, Ticks)
 

Creates a new <a href="T_GSF_PhasorProtocols_IEEE1344_CommonFrameHeader">CommonFrameHeader</a> from specified parameters.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_IEEE1344">GSF.PhasorProtocols.IEEE1344</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public CommonFrameHeader(
	<a href="T_GSF_PhasorProtocols_IEEE1344_FrameType">FrameType</a> typeID,
	<a href="T_GSF_Ticks">Ticks</a> timestamp
)
```

**VB**<br />
``` VB
Public Sub New ( 
	typeID As <a href="T_GSF_PhasorProtocols_IEEE1344_FrameType">FrameType</a>,
	timestamp As <a href="T_GSF_Ticks">Ticks</a>
)
```

**C++**<br />
``` C++
public:
CommonFrameHeader(
	<a href="T_GSF_PhasorProtocols_IEEE1344_FrameType">FrameType</a> typeID, 
	<a href="T_GSF_Ticks">Ticks</a> timestamp
)
```

**F#**<br />
``` F#
new : 
        typeID : <a href="T_GSF_PhasorProtocols_IEEE1344_FrameType">FrameType</a> * 
        timestamp : <a href="T_GSF_Ticks">Ticks</a> -> CommonFrameHeader
```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.IEEE1344.CommonFrameHeader = function(typeID, timestamp);
```


#### Parameters
&nbsp;<dl><dt>typeID</dt><dd>Type: <a href="T_GSF_PhasorProtocols_IEEE1344_FrameType">GSF.PhasorProtocols.IEEE1344.FrameType</a><br />The IEEE 1344 specific frame type of this frame.</dd><dt>timestamp</dt><dd>Type: <a href="T_GSF_Ticks">GSF.Ticks</a><br />The timestamp of this frame.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_IEEE1344_CommonFrameHeader">CommonFrameHeader Class</a><br /><a href="Overload_GSF_PhasorProtocols_IEEE1344_CommonFrameHeader__ctor">CommonFrameHeader Overload</a><br /><a href="N_GSF_PhasorProtocols_IEEE1344">GSF.PhasorProtocols.IEEE1344 Namespace</a><br />