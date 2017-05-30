# Phasor Constructor (PhasorType, Double, Double)
 

Creates a <a href="T_GSF_Units_EE_Phasor">Phasor</a> of the specified *type* from the given rectangular values.

**Namespace:**&nbsp;<a href="N_GSF_Units_EE">GSF.Units.EE</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public Phasor(
	<a href="T_GSF_Units_EE_PhasorType">PhasorType</a> type,
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> real,
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> imaginary
)
```

**VB**<br />
``` VB
Public Sub New ( 
	type As <a href="T_GSF_Units_EE_PhasorType">PhasorType</a>,
	real As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>,
	imaginary As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>
)
```

**C++**<br />
``` C++
public:
Phasor(
	<a href="T_GSF_Units_EE_PhasorType">PhasorType</a> type, 
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> real, 
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> imaginary
)
```

**F#**<br />
``` F#
new : 
        type : <a href="T_GSF_Units_EE_PhasorType">PhasorType</a> * 
        real : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> * 
        imaginary : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> -> Phasor
```

**JavaScript**<br />
``` JavaScript
GSF.Units.EE.Phasor = function(type, real, imaginary);
```


#### Parameters
&nbsp;<dl><dt>type</dt><dd>Type: <a href="T_GSF_Units_EE_PhasorType">GSF.Units.EE.PhasorType</a><br />Type of phasor, i.e., current or voltage.</dd><dt>real</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The real component of the <a href="T_GSF_ComplexNumber">ComplexNumber</a>.</dd><dt>imaginary</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The imaginary component of the <a href="T_GSF_ComplexNumber">ComplexNumber</a>.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Units_EE_Phasor">Phasor Structure</a><br /><a href="Overload_GSF_Units_EE_Phasor__ctor">Phasor Overload</a><br /><a href="N_GSF_Units_EE">GSF.Units.EE Namespace</a><br />