# ChannelDefinitionBase.ScalePerBit Property 
 

Gets the scale/bit for the <a href="P_GSF_PhasorProtocols_ChannelDefinitionBase_ScalingValue">ScalingValue</a> of this <a href="T_GSF_PhasorProtocols_ChannelDefinitionBase">ChannelDefinitionBase</a>.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> ScalePerBit { get; }
```

**VB**<br />
``` VB
Public Overridable ReadOnly Property ScalePerBit As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>
	Get
```

**C++**<br />
``` C++
public:
virtual property <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> ScalePerBit {
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> get ();
}
```

**F#**<br />
``` F#
abstract ScalePerBit : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> with get
override ScalePerBit : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> with get
```

**JavaScript**<br />
``` JavaScript
function get_ScalePerBit();

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>

#### Implements
<a href="P_GSF_PhasorProtocols_IChannelDefinition_ScalePerBit">IChannelDefinition.ScalePerBit</a><br />

## Remarks
The base implementation assumes scale/bit of 10^-5.

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_ChannelDefinitionBase">ChannelDefinitionBase Class</a><br /><a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />