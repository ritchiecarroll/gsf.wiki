# DigitalDefinition.BodyImage Property 
 

Gets the binary body image of the <a href="T_GSF_PhasorProtocols_BPAPDCstream_DigitalDefinition">DigitalDefinition</a> object.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_BPAPDCstream">GSF.PhasorProtocols.BPAPDCstream</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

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
BPA PDCstream does not include digital definition in descriptor packet. Only a count of available values is defined in the data frame.

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_BPAPDCstream_DigitalDefinition">DigitalDefinition Class</a><br /><a href="N_GSF_PhasorProtocols_BPAPDCstream">GSF.PhasorProtocols.BPAPDCstream Namespace</a><br />