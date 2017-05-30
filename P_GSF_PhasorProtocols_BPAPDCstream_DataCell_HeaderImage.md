# DataCell.HeaderImage Property 
 

Gets the binary header image of the <a href="T_GSF_PhasorProtocols_BPAPDCstream_DataCell">DataCell</a> object.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_BPAPDCstream">GSF.PhasorProtocols.BPAPDCstream</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected override <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] HeaderImage { get; }
```

**VB**<br />
``` VB
Protected Overrides ReadOnly Property HeaderImage As <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>()
	Get
```

**C++**<br />
``` C++
protected:
virtual property array<<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a>>^ HeaderImage {
	array<<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a>>^ get () override;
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
Although this BPA PDCstream implementation <a href="T_GSF_PhasorProtocols_BPAPDCstream_DataCell">DataCell</a> will correctly parse a PDCxchng style stream, one will not be produced. Only a fully formatted stream will ever be produced.

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_BPAPDCstream_DataCell">DataCell Class</a><br /><a href="N_GSF_PhasorProtocols_BPAPDCstream">GSF.PhasorProtocols.BPAPDCstream Namespace</a><br />