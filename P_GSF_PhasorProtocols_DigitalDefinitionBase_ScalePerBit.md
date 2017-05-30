# DigitalDefinitionBase.ScalePerBit Property 
 

Gets the scale/bit for the <a href="P_GSF_PhasorProtocols_DigitalDefinitionBase_ScalingValue">ScalingValue</a> of this <a href="T_GSF_PhasorProtocols_DigitalDefinitionBase">DigitalDefinitionBase</a>.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>.Never)]
public override sealed <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> ScalePerBit { get; }
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>.Never)>
Public Overrides NotOverridable ReadOnly Property ScalePerBit As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>
	Get
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>::Never)]
virtual property <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> ScalePerBit {
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> get () override sealed;
}
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>.Never)>]
abstract ScalePerBit : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> with get
[<<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>.Never)>]
override ScalePerBit : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> with get
```

**JavaScript**<br />
``` JavaScript
function get_ScalePerBit();

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>

#### Implements
<a href="P_GSF_PhasorProtocols_IChannelDefinition_ScalePerBit">IChannelDefinition.ScalePerBit</a><br /><a href="P_GSF_PhasorProtocols_IChannelDefinition_ScalePerBit">IChannelDefinition.ScalePerBit</a><br />

## Remarks
Scale/bit for digital values will always be 1.0.

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_DigitalDefinitionBase">DigitalDefinitionBase Class</a><br /><a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />