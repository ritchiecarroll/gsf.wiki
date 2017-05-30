# PhasorDefinition.ConversionFactor Property 
 

Gets or sets the conversion factor of this <a href="T_GSF_PhasorProtocols_ChannelDefinitionBase">ChannelDefinitionBase</a>.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_BPAPDCstream">GSF.PhasorProtocols.BPAPDCstream</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>.Never)]
public override <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> ConversionFactor { get; set; }
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>.Never)>
Public Overrides Property ConversionFactor As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>::Never)]
virtual property <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> ConversionFactor {
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> get () override;
	void set (<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> value) override;
}
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>.Never)>]
abstract ConversionFactor : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> with get, set
[<<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>.Never)>]
override ConversionFactor : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> with get, set
```

**JavaScript**<br />
``` JavaScript
function get_ConversionFactor();
function set_ConversionFactor(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>

#### Implements
<a href="P_GSF_PhasorProtocols_IChannelDefinition_ConversionFactor">IChannelDefinition.ConversionFactor</a><br />

## Remarks
This method is hidden from the consumer since BPA PDCstream uses a custom conversion factor. Property always returns 1.0, updates are ignored.

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_BPAPDCstream_PhasorDefinition">PhasorDefinition Class</a><br /><a href="N_GSF_PhasorProtocols_BPAPDCstream">GSF.PhasorProtocols.BPAPDCstream Namespace</a><br />