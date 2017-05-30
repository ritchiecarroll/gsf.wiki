# FrameParser.RedundantFramesPerPacket Property 
 

Gets the number of redundant frames in each packet.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_IEC61850_90_5">GSF.PhasorProtocols.IEC61850_90_5</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public override <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> RedundantFramesPerPacket { get; }
```

**VB**<br />
``` VB
Public Overrides ReadOnly Property RedundantFramesPerPacket As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
	Get
```

**C++**<br />
``` C++
public:
virtual property <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> RedundantFramesPerPacket {
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> get () override;
}
```

**F#**<br />
``` F#
abstract RedundantFramesPerPacket : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> with get
override RedundantFramesPerPacket : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> with get
```

**JavaScript**<br />
``` JavaScript
function get_RedundantFramesPerPacket();

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>

#### Implements
<a href="P_GSF_PhasorProtocols_IFrameParser_RedundantFramesPerPacket">IFrameParser.RedundantFramesPerPacket</a><br />

## Remarks
This value is used when calculating statistics. It is assumed that for each frame that is received, that frame will be included in the next `n` packets, where `n` is the number of redundant frames per packet.

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_IEC61850_90_5_FrameParser">FrameParser Class</a><br /><a href="N_GSF_PhasorProtocols_IEC61850_90_5">GSF.PhasorProtocols.IEC61850_90_5 Namespace</a><br />