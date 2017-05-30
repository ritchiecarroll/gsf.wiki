# FrequencyDefinitionBase.NominalFrequency Property 
 

Gets the nominal <a href="T_GSF_Units_EE_LineFrequency">LineFrequency</a> of this <a href="T_GSF_PhasorProtocols_FrequencyDefinitionBase">FrequencyDefinitionBase</a>.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual <a href="T_GSF_Units_EE_LineFrequency">LineFrequency</a> NominalFrequency { get; }
```

**VB**<br />
``` VB
Public Overridable ReadOnly Property NominalFrequency As <a href="T_GSF_Units_EE_LineFrequency">LineFrequency</a>
	Get
```

**C++**<br />
``` C++
public:
virtual property <a href="T_GSF_Units_EE_LineFrequency">LineFrequency</a> NominalFrequency {
	<a href="T_GSF_Units_EE_LineFrequency">LineFrequency</a> get ();
}
```

**F#**<br />
``` F#
abstract NominalFrequency : <a href="T_GSF_Units_EE_LineFrequency">LineFrequency</a> with get
override NominalFrequency : <a href="T_GSF_Units_EE_LineFrequency">LineFrequency</a> with get
```

**JavaScript**<br />
``` JavaScript
function get_NominalFrequency();

```


#### Property Value
Type: <a href="T_GSF_Units_EE_LineFrequency">LineFrequency</a>

#### Implements
<a href="P_GSF_PhasorProtocols_IFrequencyDefinition_NominalFrequency">IFrequencyDefinition.NominalFrequency</a><br />

## Remarks
Value returned is the <a href="P_GSF_PhasorProtocols_IConfigurationCell_NominalFrequency">NominalFrequency</a> and is exposed here just for convenience.

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_FrequencyDefinitionBase">FrequencyDefinitionBase Class</a><br /><a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />