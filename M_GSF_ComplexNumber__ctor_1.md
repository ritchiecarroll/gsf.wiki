# ComplexNumber Constructor (Angle, Double)
 

Creates a <a href="T_GSF_ComplexNumber">ComplexNumber</a> from the given polar values.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public ComplexNumber(
	<a href="T_GSF_Units_Angle">Angle</a> angle,
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> magnitude
)
```

**VB**<br />
``` VB
Public Sub New ( 
	angle As <a href="T_GSF_Units_Angle">Angle</a>,
	magnitude As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>
)
```

**C++**<br />
``` C++
public:
ComplexNumber(
	<a href="T_GSF_Units_Angle">Angle</a> angle, 
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> magnitude
)
```

**F#**<br />
``` F#
new : 
        angle : <a href="T_GSF_Units_Angle">Angle</a> * 
        magnitude : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> -> ComplexNumber
```

**JavaScript**<br />
``` JavaScript
GSF.ComplexNumber = function(angle, magnitude);
```


#### Parameters
&nbsp;<dl><dt>angle</dt><dd>Type: <a href="T_GSF_Units_Angle">GSF.Units.Angle</a><br />The <a href="P_GSF_ComplexNumber_Angle">Angle</a> component, in radians, of the <a href="T_GSF_ComplexNumber">ComplexNumber</a>.</dd><dt>magnitude</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The magnitude (or absolute value) component of the <a href="T_GSF_ComplexNumber">ComplexNumber</a>.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_ComplexNumber">ComplexNumber Structure</a><br /><a href="Overload_GSF_ComplexNumber__ctor">ComplexNumber Overload</a><br /><a href="N_GSF">GSF Namespace</a><br />