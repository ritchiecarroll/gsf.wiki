# Phasor Constructor (PhasorType, ComplexNumber)
 

Creates a <a href="T_GSF_Units_EE_Phasor">Phasor</a> of the specified *type* from the given <a href="T_GSF_ComplexNumber">ComplexNumber</a>.

**Namespace:**&nbsp;<a href="N_GSF_Units_EE">GSF.Units.EE</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public Phasor(
	<a href="T_GSF_Units_EE_PhasorType">PhasorType</a> type,
	<a href="T_GSF_ComplexNumber">ComplexNumber</a> z
)
```

**VB**<br />
``` VB
Public Sub New ( 
	type As <a href="T_GSF_Units_EE_PhasorType">PhasorType</a>,
	z As <a href="T_GSF_ComplexNumber">ComplexNumber</a>
)
```

**C++**<br />
``` C++
public:
Phasor(
	<a href="T_GSF_Units_EE_PhasorType">PhasorType</a> type, 
	<a href="T_GSF_ComplexNumber">ComplexNumber</a> z
)
```

**F#**<br />
``` F#
new : 
        type : <a href="T_GSF_Units_EE_PhasorType">PhasorType</a> * 
        z : <a href="T_GSF_ComplexNumber">ComplexNumber</a> -> Phasor
```

**JavaScript**<br />
``` JavaScript
GSF.Units.EE.Phasor = function(type, z);
```


#### Parameters
&nbsp;<dl><dt>type</dt><dd>Type: <a href="T_GSF_Units_EE_PhasorType">GSF.Units.EE.PhasorType</a><br />Type of phasor, i.e., current or voltage.</dd><dt>z</dt><dd>Type: <a href="T_GSF_ComplexNumber">GSF.ComplexNumber</a><br /><a href="T_GSF_ComplexNumber">ComplexNumber</a> to be copied.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Units_EE_Phasor">Phasor Structure</a><br /><a href="Overload_GSF_Units_EE_Phasor__ctor">Phasor Overload</a><br /><a href="N_GSF_Units_EE">GSF.Units.EE Namespace</a><br />