# ConfigurationCellBase.FrequencyDataFormat Property 
 

Gets or sets the <a href="T_GSF_PhasorProtocols_DataFormat">DataFormat</a> of the <a href="P_GSF_PhasorProtocols_ConfigurationCellBase_FrequencyDefinition">FrequencyDefinition</a> of this <a href="T_GSF_PhasorProtocols_ConfigurationCellBase">ConfigurationCellBase</a>.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public abstract <a href="T_GSF_PhasorProtocols_DataFormat">DataFormat</a> FrequencyDataFormat { get; set; }
```

**VB**<br />
``` VB
Public MustOverride Property FrequencyDataFormat As <a href="T_GSF_PhasorProtocols_DataFormat">DataFormat</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
virtual property <a href="T_GSF_PhasorProtocols_DataFormat">DataFormat</a> FrequencyDataFormat {
	<a href="T_GSF_PhasorProtocols_DataFormat">DataFormat</a> get () abstract;
	void set (<a href="T_GSF_PhasorProtocols_DataFormat">DataFormat</a> value) abstract;
}
```

**F#**<br />
``` F#
abstract FrequencyDataFormat : <a href="T_GSF_PhasorProtocols_DataFormat">DataFormat</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_FrequencyDataFormat();
function set_FrequencyDataFormat(value);
```


#### Property Value
Type: <a href="T_GSF_PhasorProtocols_DataFormat">DataFormat</a>

#### Implements
<a href="P_GSF_PhasorProtocols_IConfigurationCell_FrequencyDataFormat">IConfigurationCell.FrequencyDataFormat</a><br />

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_ConfigurationCellBase">ConfigurationCellBase Class</a><br /><a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />