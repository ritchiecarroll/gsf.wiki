# IChannelFrameParsingState(*T*).ValidateCheckSum Property 
 

Gets or sets flag that determines if frame's check-sum should be validated.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> ValidateCheckSum { get; set; }
```

**VB**<br />
``` VB
Property ValidateCheckSum As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
	Get
	Set
```

**C++**<br />
``` C++
property <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> ValidateCheckSum {
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> value);
}
```

**F#**<br />
``` F#
abstract ValidateCheckSum : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_ValidateCheckSum();
function set_ValidateCheckSum(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>

## Remarks
It is expected that this will normally be left as `true`.

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_IChannelFrameParsingState_1">IChannelFrameParsingState(T) Interface</a><br /><a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />