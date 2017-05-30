# FrequencyDefinitionBase.Offset Property 
 

Gets or sets the offset of this <a href="T_GSF_PhasorProtocols_FrequencyDefinitionBase">FrequencyDefinitionBase</a>.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public override <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> Offset { get; set; }
```

**VB**<br />
``` VB
Public Overrides Property Offset As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
virtual property <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> Offset {
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> get () override;
	void set (<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> value) override;
}
```

**F#**<br />
``` F#
abstract Offset : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> with get, set
override Offset : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> with get, set
```

**JavaScript**<br />
``` JavaScript
function get_Offset();
function set_Offset(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>

#### Implements
<a href="P_GSF_PhasorProtocols_IChannelDefinition_Offset">IChannelDefinition.Offset</a><br /><a href="P_GSF_PhasorProtocols_IChannelDefinition_Offset">IChannelDefinition.Offset</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8a7a4e64" target="_blank">NotSupportedException</a></td><td>Frequency offset is read-only; value is determined by nominal frequency specified in containing configuration cell.</td></tr></table>

## Remarks
Offset for frequency values will always be the nominal frequency as defined in parent configuration cell; assigning a value is not supported.

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_FrequencyDefinitionBase">FrequencyDefinitionBase Class</a><br /><a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />