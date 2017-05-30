# PhasorDefinitionBase.VoltageReference Property 
 

Gets or sets the associated <a href="T_GSF_PhasorProtocols_IPhasorDefinition">IPhasorDefinition</a> that represents the voltage reference (if any).

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual <a href="T_GSF_PhasorProtocols_IPhasorDefinition">IPhasorDefinition</a> VoltageReference { get; set; }
```

**VB**<br />
``` VB
Public Overridable Property VoltageReference As <a href="T_GSF_PhasorProtocols_IPhasorDefinition">IPhasorDefinition</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
virtual property <a href="T_GSF_PhasorProtocols_IPhasorDefinition">IPhasorDefinition</a>^ VoltageReference {
	<a href="T_GSF_PhasorProtocols_IPhasorDefinition">IPhasorDefinition</a>^ get ();
	void set (<a href="T_GSF_PhasorProtocols_IPhasorDefinition">IPhasorDefinition</a>^ value);
}
```

**F#**<br />
``` F#
abstract VoltageReference : <a href="T_GSF_PhasorProtocols_IPhasorDefinition">IPhasorDefinition</a> with get, set
override VoltageReference : <a href="T_GSF_PhasorProtocols_IPhasorDefinition">IPhasorDefinition</a> with get, set
```

**JavaScript**<br />
``` JavaScript
function get_VoltageReference();
function set_VoltageReference(value);
```


#### Property Value
Type: <a href="T_GSF_PhasorProtocols_IPhasorDefinition">IPhasorDefinition</a>

#### Implements
<a href="P_GSF_PhasorProtocols_IPhasorDefinition_VoltageReference">IPhasorDefinition.VoltageReference</a><br />

## Remarks
This only applies to current phasors.

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_PhasorDefinitionBase">PhasorDefinitionBase Class</a><br /><a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />