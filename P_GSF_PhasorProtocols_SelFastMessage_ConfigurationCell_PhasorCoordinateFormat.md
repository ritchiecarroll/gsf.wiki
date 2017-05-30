# ConfigurationCell.PhasorCoordinateFormat Property 
 

Gets or sets the <a href="T_GSF_PhasorProtocols_CoordinateFormat">CoordinateFormat</a> for the <a href="T_GSF_PhasorProtocols_IPhasorDefinition">IPhasorDefinition</a> objects in the <a href="P_GSF_PhasorProtocols_ConfigurationCellBase_PhasorDefinitions">PhasorDefinitions</a> of this <a href="T_GSF_PhasorProtocols_SelFastMessage_ConfigurationCell">ConfigurationCell</a>.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_SelFastMessage">GSF.PhasorProtocols.SelFastMessage</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public override <a href="T_GSF_PhasorProtocols_CoordinateFormat">CoordinateFormat</a> PhasorCoordinateFormat { get; set; }
```

**VB**<br />
``` VB
Public Overrides Property PhasorCoordinateFormat As <a href="T_GSF_PhasorProtocols_CoordinateFormat">CoordinateFormat</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
virtual property <a href="T_GSF_PhasorProtocols_CoordinateFormat">CoordinateFormat</a> PhasorCoordinateFormat {
	<a href="T_GSF_PhasorProtocols_CoordinateFormat">CoordinateFormat</a> get () override;
	void set (<a href="T_GSF_PhasorProtocols_CoordinateFormat">CoordinateFormat</a> value) override;
}
```

**F#**<br />
``` F#
abstract PhasorCoordinateFormat : <a href="T_GSF_PhasorProtocols_CoordinateFormat">CoordinateFormat</a> with get, set
override PhasorCoordinateFormat : <a href="T_GSF_PhasorProtocols_CoordinateFormat">CoordinateFormat</a> with get, set
```

**JavaScript**<br />
``` JavaScript
function get_PhasorCoordinateFormat();
function set_PhasorCoordinateFormat(value);
```


#### Property Value
Type: <a href="T_GSF_PhasorProtocols_CoordinateFormat">CoordinateFormat</a>

#### Implements
<a href="P_GSF_PhasorProtocols_IConfigurationCell_PhasorCoordinateFormat">IConfigurationCell.PhasorCoordinateFormat</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8a7a4e64" target="_blank">NotSupportedException</a></td><td>SEL Fast Message only supports polar phasor data.</td></tr></table>

## Remarks
This property only supports polar phasor data; SEL Fast Message doesn't transport rectangular phasor values.

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_SelFastMessage_ConfigurationCell">ConfigurationCell Class</a><br /><a href="N_GSF_PhasorProtocols_SelFastMessage">GSF.PhasorProtocols.SelFastMessage Namespace</a><br />