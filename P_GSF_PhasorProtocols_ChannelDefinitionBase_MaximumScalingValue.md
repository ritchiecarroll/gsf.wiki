# ChannelDefinitionBase.MaximumScalingValue Property 
 

Gets the maximum value for the <a href="P_GSF_PhasorProtocols_ChannelDefinitionBase_ScalingValue">ScalingValue</a> of this <a href="T_GSF_PhasorProtocols_ChannelDefinitionBase">ChannelDefinitionBase</a>.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">uint</a> MaximumScalingValue { get; }
```

**VB**<br />
``` VB
Public Overridable ReadOnly Property MaximumScalingValue As <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">UInteger</a>
	Get
```

**C++**<br />
``` C++
public:
virtual property <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">unsigned int</a> MaximumScalingValue {
	<a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">unsigned int</a> get ();
}
```

**F#**<br />
``` F#
abstract MaximumScalingValue : <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">uint32</a> with get
override MaximumScalingValue : <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">uint32</a> with get
```

**JavaScript**<br />
``` JavaScript
function get_MaximumScalingValue();

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">UInt32</a>

#### Implements
<a href="P_GSF_PhasorProtocols_IChannelDefinition_MaximumScalingValue">IChannelDefinition.MaximumScalingValue</a><br />

## Remarks
The base implementation accomodates maximum scaling factor of 24-bits of space.

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_ChannelDefinitionBase">ChannelDefinitionBase Class</a><br /><a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />