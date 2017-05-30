# IConfigurationFrame.SetNominalFrequency Method 
 

Sets a new nominal <a href="T_GSF_Units_EE_LineFrequency">LineFrequency</a> for all <a href="T_GSF_PhasorProtocols_IFrequencyDefinition">IFrequencyDefinition</a> elements of each <a href="T_GSF_PhasorProtocols_IConfigurationCell">IConfigurationCell</a> in the <a href="P_GSF_PhasorProtocols_IConfigurationFrame_Cells">Cells</a> collection.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
void SetNominalFrequency(
	<a href="T_GSF_Units_EE_LineFrequency">LineFrequency</a> value
)
```

**VB**<br />
``` VB
Sub SetNominalFrequency ( 
	value As <a href="T_GSF_Units_EE_LineFrequency">LineFrequency</a>
)
```

**C++**<br />
``` C++
void SetNominalFrequency(
	<a href="T_GSF_Units_EE_LineFrequency">LineFrequency</a> value
)
```

**F#**<br />
``` F#
abstract SetNominalFrequency : 
        value : <a href="T_GSF_Units_EE_LineFrequency">LineFrequency</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
function SetNominalFrequency(value);
```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="T_GSF_Units_EE_LineFrequency">GSF.Units.EE.LineFrequency</a><br />New nominal <a href="T_GSF_Units_EE_LineFrequency">LineFrequency</a> for <a href="T_GSF_PhasorProtocols_IFrequencyDefinition">IFrequencyDefinition</a> elements.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_IConfigurationFrame">IConfigurationFrame Interface</a><br /><a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />