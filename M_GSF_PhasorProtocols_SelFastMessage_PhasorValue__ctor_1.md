# PhasorValue Constructor (DataCell, PhasorDefinition, Angle, Double)
 

Creates a new <a href="T_GSF_PhasorProtocols_SelFastMessage_PhasorValue">PhasorValue</a> from specified parameters.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_SelFastMessage">GSF.PhasorProtocols.SelFastMessage</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public PhasorValue(
	<a href="T_GSF_PhasorProtocols_SelFastMessage_DataCell">DataCell</a> parent,
	<a href="T_GSF_PhasorProtocols_SelFastMessage_PhasorDefinition">PhasorDefinition</a> phasorDefinition,
	<a href="T_GSF_Units_Angle">Angle</a> angle,
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> magnitude
)
```

**VB**<br />
``` VB
Public Sub New ( 
	parent As <a href="T_GSF_PhasorProtocols_SelFastMessage_DataCell">DataCell</a>,
	phasorDefinition As <a href="T_GSF_PhasorProtocols_SelFastMessage_PhasorDefinition">PhasorDefinition</a>,
	angle As <a href="T_GSF_Units_Angle">Angle</a>,
	magnitude As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>
)
```

**C++**<br />
``` C++
public:
PhasorValue(
	<a href="T_GSF_PhasorProtocols_SelFastMessage_DataCell">DataCell</a>^ parent, 
	<a href="T_GSF_PhasorProtocols_SelFastMessage_PhasorDefinition">PhasorDefinition</a>^ phasorDefinition, 
	<a href="T_GSF_Units_Angle">Angle</a> angle, 
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> magnitude
)
```

**F#**<br />
``` F#
new : 
        parent : <a href="T_GSF_PhasorProtocols_SelFastMessage_DataCell">DataCell</a> * 
        phasorDefinition : <a href="T_GSF_PhasorProtocols_SelFastMessage_PhasorDefinition">PhasorDefinition</a> * 
        angle : <a href="T_GSF_Units_Angle">Angle</a> * 
        magnitude : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> -> PhasorValue
```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.SelFastMessage.PhasorValue = function(parent, phasorDefinition, angle, magnitude);
```


#### Parameters
&nbsp;<dl><dt>parent</dt><dd>Type: <a href="T_GSF_PhasorProtocols_SelFastMessage_DataCell">GSF.PhasorProtocols.SelFastMessage.DataCell</a><br />The <a href="T_GSF_PhasorProtocols_SelFastMessage_DataCell">DataCell</a> parent of this <a href="T_GSF_PhasorProtocols_SelFastMessage_PhasorValue">PhasorValue</a>.</dd><dt>phasorDefinition</dt><dd>Type: <a href="T_GSF_PhasorProtocols_SelFastMessage_PhasorDefinition">GSF.PhasorProtocols.SelFastMessage.PhasorDefinition</a><br />The <a href="T_GSF_PhasorProtocols_SelFastMessage_PhasorDefinition">PhasorDefinition</a> associated with this <a href="T_GSF_PhasorProtocols_SelFastMessage_PhasorValue">PhasorValue</a>.</dd><dt>angle</dt><dd>Type: <a href="T_GSF_Units_Angle">GSF.Units.Angle</a><br />The <a href="T_GSF_Units_Angle">Angle</a> value (a.k.a., the argument) of this <a href="T_GSF_PhasorProtocols_SelFastMessage_PhasorValue">PhasorValue</a>, in radians.</dd><dt>magnitude</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The magnitude value (a.k.a., the absolute value or modulus) of this <a href="T_GSF_PhasorProtocols_SelFastMessage_PhasorValue">PhasorValue</a>.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_SelFastMessage_PhasorValue">PhasorValue Class</a><br /><a href="Overload_GSF_PhasorProtocols_SelFastMessage_PhasorValue__ctor">PhasorValue Overload</a><br /><a href="N_GSF_PhasorProtocols_SelFastMessage">GSF.PhasorProtocols.SelFastMessage Namespace</a><br />