# Phasor.CalculateComplexPower Method 
 

Calculates complex power S, i.e., total volt-amperes power vector, from a voltage and current phasor.

**Namespace:**&nbsp;<a href="N_GSF_Units_EE">GSF.Units.EE</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="T_GSF_ComplexNumber">ComplexNumber</a> CalculateComplexPower(
	<a href="T_GSF_Units_EE_Phasor">Phasor</a> voltage,
	<a href="T_GSF_Units_EE_Phasor">Phasor</a> current
)
```

**VB**<br />
``` VB
Public Shared Function CalculateComplexPower ( 
	voltage As <a href="T_GSF_Units_EE_Phasor">Phasor</a>,
	current As <a href="T_GSF_Units_EE_Phasor">Phasor</a>
) As <a href="T_GSF_ComplexNumber">ComplexNumber</a>
```

**C++**<br />
``` C++
public:
static <a href="T_GSF_ComplexNumber">ComplexNumber</a> CalculateComplexPower(
	<a href="T_GSF_Units_EE_Phasor">Phasor</a> voltage, 
	<a href="T_GSF_Units_EE_Phasor">Phasor</a> current
)
```

**F#**<br />
``` F#
static member CalculateComplexPower : 
        voltage : <a href="T_GSF_Units_EE_Phasor">Phasor</a> * 
        current : <a href="T_GSF_Units_EE_Phasor">Phasor</a> -> <a href="T_GSF_ComplexNumber">ComplexNumber</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Units.EE.Phasor.CalculateComplexPower = function(voltage, current);
```


#### Parameters
&nbsp;<dl><dt>voltage</dt><dd>Type: <a href="T_GSF_Units_EE_Phasor">GSF.Units.EE.Phasor</a><br />Voltage phasor.</dd><dt>current</dt><dd>Type: <a href="T_GSF_Units_EE_Phasor">GSF.Units.EE.Phasor</a><br />Current phasor.</dd></dl>

#### Return Value
Type: <a href="T_GSF_ComplexNumber">ComplexNumber</a><br />Calculated complex volt-amperes from specified *voltage* and *current* phasors.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>*voltage* and *current* must have proper <a href="F_GSF_Units_EE_Phasor_Type">Type</a>.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Units_EE_Phasor">Phasor Structure</a><br /><a href="N_GSF_Units_EE">GSF.Units.EE Namespace</a><br />