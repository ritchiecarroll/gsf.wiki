# ChannelBase.HeaderImage Property 
 

Gets the binary header image of the <a href="T_GSF_PhasorProtocols_ChannelBase">ChannelBase</a> object.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] HeaderImage { get; }
```

**VB**<br />
``` VB
Protected Overridable ReadOnly Property HeaderImage As <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>()
	Get
```

**C++**<br />
``` C++
protected:
virtual property array<<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a>>^ HeaderImage {
	array<<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a>>^ get ();
}
```

**F#**<br />
``` F#
abstract HeaderImage : <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] with get
override HeaderImage : <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] with get
```

**JavaScript**<br />
``` JavaScript
function get_HeaderImage();

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>[]

## Remarks
This property is typically overridden by a specific protocol implementation.

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_ChannelBase">ChannelBase Class</a><br /><a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />