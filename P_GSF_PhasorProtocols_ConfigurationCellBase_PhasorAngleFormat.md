# ConfigurationCellBase.PhasorAngleFormat Property 
 

Gets or sets the <a href="T_GSF_PhasorProtocols_AngleFormat">AngleFormat</a> for the <a href="T_GSF_PhasorProtocols_IPhasorDefinition">IPhasorDefinition</a> objects in the <a href="P_GSF_PhasorProtocols_ConfigurationCellBase_PhasorDefinitions">PhasorDefinitions</a> of this <a href="T_GSF_PhasorProtocols_ConfigurationCellBase">ConfigurationCellBase</a>.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual <a href="T_GSF_PhasorProtocols_AngleFormat">AngleFormat</a> PhasorAngleFormat { get; set; }
```

**VB**<br />
``` VB
Public Overridable Property PhasorAngleFormat As <a href="T_GSF_PhasorProtocols_AngleFormat">AngleFormat</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
virtual property <a href="T_GSF_PhasorProtocols_AngleFormat">AngleFormat</a> PhasorAngleFormat {
	<a href="T_GSF_PhasorProtocols_AngleFormat">AngleFormat</a> get ();
	void set (<a href="T_GSF_PhasorProtocols_AngleFormat">AngleFormat</a> value);
}
```

**F#**<br />
``` F#
abstract PhasorAngleFormat : <a href="T_GSF_PhasorProtocols_AngleFormat">AngleFormat</a> with get, set
override PhasorAngleFormat : <a href="T_GSF_PhasorProtocols_AngleFormat">AngleFormat</a> with get, set
```

**JavaScript**<br />
``` JavaScript
function get_PhasorAngleFormat();
function set_PhasorAngleFormat(value);
```


#### Property Value
Type: <a href="T_GSF_PhasorProtocols_AngleFormat">AngleFormat</a>

#### Implements
<a href="P_GSF_PhasorProtocols_IConfigurationCell_PhasorAngleFormat">IConfigurationCell.PhasorAngleFormat</a><br />

## Remarks
Base class defines default angle format since this is rarely not radians.

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_ConfigurationCellBase">ConfigurationCellBase Class</a><br /><a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />