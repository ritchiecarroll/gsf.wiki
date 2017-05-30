# FrequencyValueBase.BodyImage Property 
 

Gets the binary body image of the <a href="T_GSF_PhasorProtocols_FrequencyValueBase">FrequencyValueBase</a> object.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected override <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] BodyImage { get; }
```

**VB**<br />
``` VB
Protected Overrides ReadOnly Property BodyImage As <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>()
	Get
```

**C++**<br />
``` C++
protected:
virtual property array<<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a>>^ BodyImage {
	array<<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a>>^ get () override;
}
```

**F#**<br />
``` F#
abstract BodyImage : <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] with get
override BodyImage : <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] with get
```

**JavaScript**<br />
``` JavaScript
function get_BodyImage();

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>[]

## Remarks
The base implementation assumes fixed integer values are represented as 16-bit signed integers and floating point values are represented as 32-bit single-precision floating-point values (i.e., short and float data types respectively).

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_FrequencyValueBase">FrequencyValueBase Class</a><br /><a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />