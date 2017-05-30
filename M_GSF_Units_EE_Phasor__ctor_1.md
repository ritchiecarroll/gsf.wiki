# Phasor Constructor (PhasorType, Angle, Double)
 

Creates a <a href="T_GSF_Units_EE_Phasor">Phasor</a> of the specified *type* from the given polar values.

**Namespace:**&nbsp;<a href="N_GSF_Units_EE">GSF.Units.EE</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public Phasor(
	<a href="T_GSF_Units_EE_PhasorType">PhasorType</a> type,
	<a href="T_GSF_Units_Angle">Angle</a> angle,
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> magnitude
)
```

**VB**<br />
``` VB
Public Sub New ( 
	type As <a href="T_GSF_Units_EE_PhasorType">PhasorType</a>,
	angle As <a href="T_GSF_Units_Angle">Angle</a>,
	magnitude As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>
)
```

**C++**<br />
``` C++
public:
Phasor(
	<a href="T_GSF_Units_EE_PhasorType">PhasorType</a> type, 
	<a href="T_GSF_Units_Angle">Angle</a> angle, 
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> magnitude
)
```

**F#**<br />
``` F#
new : 
        type : <a href="T_GSF_Units_EE_PhasorType">PhasorType</a> * 
        angle : <a href="T_GSF_Units_Angle">Angle</a> * 
        magnitude : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> -> Phasor
```

**JavaScript**<br />
``` JavaScript
GSF.Units.EE.Phasor = function(type, angle, magnitude);
```


#### Parameters
&nbsp;<dl><dt>type</dt><dd>Type: <a href="T_GSF_Units_EE_PhasorType">GSF.Units.EE.PhasorType</a><br />Type of phasor, i.e., current or voltage.</dd><dt>angle</dt><dd>Type: <a href="T_GSF_Units_Angle">GSF.Units.Angle</a><br />The <a href="T_GSF_Units_Angle">Angle</a> component, in radians, of the <a href="T_GSF_ComplexNumber">ComplexNumber</a>.</dd><dt>magnitude</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The magnitude (or absolute value) component of the <a href="T_GSF_ComplexNumber">ComplexNumber</a>.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Units_EE_Phasor">Phasor Structure</a><br /><a href="Overload_GSF_Units_EE_Phasor__ctor">Phasor Overload</a><br /><a href="N_GSF_Units_EE">GSF.Units.EE Namespace</a><br />