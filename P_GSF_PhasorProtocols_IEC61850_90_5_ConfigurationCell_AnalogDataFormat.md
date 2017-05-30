# ConfigurationCell.AnalogDataFormat Property 
 

Gets or sets the <a href="T_GSF_PhasorProtocols_DataFormat">DataFormat</a> for the <a href="T_GSF_PhasorProtocols_IAnalogDefinition">IAnalogDefinition</a> objects in the <a href="P_GSF_PhasorProtocols_ConfigurationCellBase_AnalogDefinitions">AnalogDefinitions</a> of this <a href="T_GSF_PhasorProtocols_IEC61850_90_5_ConfigurationCell">ConfigurationCell</a>.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_IEC61850_90_5">GSF.PhasorProtocols.IEC61850_90_5</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public override <a href="T_GSF_PhasorProtocols_DataFormat">DataFormat</a> AnalogDataFormat { get; set; }
```

**VB**<br />
``` VB
Public Overrides Property AnalogDataFormat As <a href="T_GSF_PhasorProtocols_DataFormat">DataFormat</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
virtual property <a href="T_GSF_PhasorProtocols_DataFormat">DataFormat</a> AnalogDataFormat {
	<a href="T_GSF_PhasorProtocols_DataFormat">DataFormat</a> get () override;
	void set (<a href="T_GSF_PhasorProtocols_DataFormat">DataFormat</a> value) override;
}
```

**F#**<br />
``` F#
abstract AnalogDataFormat : <a href="T_GSF_PhasorProtocols_DataFormat">DataFormat</a> with get, set
override AnalogDataFormat : <a href="T_GSF_PhasorProtocols_DataFormat">DataFormat</a> with get, set
```

**JavaScript**<br />
``` JavaScript
function get_AnalogDataFormat();
function set_AnalogDataFormat(value);
```


#### Property Value
Type: <a href="T_GSF_PhasorProtocols_DataFormat">DataFormat</a>

#### Implements
<a href="P_GSF_PhasorProtocols_IConfigurationCell_AnalogDataFormat">IConfigurationCell.AnalogDataFormat</a><br />

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_IEC61850_90_5_ConfigurationCell">ConfigurationCell Class</a><br /><a href="N_GSF_PhasorProtocols_IEC61850_90_5">GSF.PhasorProtocols.IEC61850_90_5 Namespace</a><br />