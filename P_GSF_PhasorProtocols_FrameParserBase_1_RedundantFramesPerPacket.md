# FrameParserBase(*TFrameIdentifier*).RedundantFramesPerPacket Property 
 

Gets the number of redundant frames in each packet.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> RedundantFramesPerPacket { get; }
```

**VB**<br />
``` VB
Public Overridable ReadOnly Property RedundantFramesPerPacket As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
	Get
```

**C++**<br />
``` C++
public:
virtual property <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> RedundantFramesPerPacket {
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> get ();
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

This base class returns 0, as most protocols do not support redundant frames.


## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_FrameParserBase_1">FrameParserBase(TFrameIdentifier) Class</a><br /><a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />