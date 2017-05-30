# ConfigurationFrame.BinaryLength Property 
 

Gets the length of the <a href="T_GSF_PhasorProtocols_Macrodyne_ConfigurationFrame">ConfigurationFrame</a>.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_Macrodyne">GSF.PhasorProtocols.Macrodyne</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public override <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> BinaryLength { get; }
```

**VB**<br />
``` VB
Public Overrides ReadOnly Property BinaryLength As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
	Get
```

**C++**<br />
``` C++
public:
virtual property <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> BinaryLength {
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> get () override;
}
```

**F#**<br />
``` F#
abstract BinaryLength : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> with get
override BinaryLength : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> with get
```

**JavaScript**<br />
``` JavaScript
function get_BinaryLength();

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>

#### Implements
<a href="P_GSF_Parsing_ISupportBinaryImage_BinaryLength">ISupportBinaryImage.BinaryLength</a><br /><a href="P_GSF_Parsing_ISupportBinaryImage_BinaryLength">ISupportBinaryImage.BinaryLength</a><br /><a href="P_GSF_Parsing_ISupportBinaryImage_BinaryLength">ISupportBinaryImage.BinaryLength</a><br />

## Remarks
This property is overridden so the length can be extended to include a 1-byte checksum.

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_Macrodyne_ConfigurationFrame">ConfigurationFrame Class</a><br /><a href="N_GSF_PhasorProtocols_Macrodyne">GSF.PhasorProtocols.Macrodyne Namespace</a><br />