# ConfigurationCell.FrequencyDataFormat Property 
 

Gets or sets the <a href="T_GSF_PhasorProtocols_DataFormat">DataFormat</a> of the <a href="T_GSF_PhasorProtocols_SelFastMessage_FrequencyDefinition">FrequencyDefinition</a> of this <a href="T_GSF_PhasorProtocols_SelFastMessage_ConfigurationCell">ConfigurationCell</a>.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_SelFastMessage">GSF.PhasorProtocols.SelFastMessage</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public override <a href="T_GSF_PhasorProtocols_DataFormat">DataFormat</a> FrequencyDataFormat { get; set; }
```

**VB**<br />
``` VB
Public Overrides Property FrequencyDataFormat As <a href="T_GSF_PhasorProtocols_DataFormat">DataFormat</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
virtual property <a href="T_GSF_PhasorProtocols_DataFormat">DataFormat</a> FrequencyDataFormat {
	<a href="T_GSF_PhasorProtocols_DataFormat">DataFormat</a> get () override;
	void set (<a href="T_GSF_PhasorProtocols_DataFormat">DataFormat</a> value) override;
}
```

**F#**<br />
``` F#
abstract FrequencyDataFormat : <a href="T_GSF_PhasorProtocols_DataFormat">DataFormat</a> with get, set
override FrequencyDataFormat : <a href="T_GSF_PhasorProtocols_DataFormat">DataFormat</a> with get, set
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

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8a7a4e64" target="_blank">NotSupportedException</a></td><td>SEL Fast Message only supports floating-point data.</td></tr></table>

## Remarks
This property only supports floating-point data; SEL Fast Message doesn't transport scaled values.

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_SelFastMessage_ConfigurationCell">ConfigurationCell Class</a><br /><a href="N_GSF_PhasorProtocols_SelFastMessage">GSF.PhasorProtocols.SelFastMessage Namespace</a><br />