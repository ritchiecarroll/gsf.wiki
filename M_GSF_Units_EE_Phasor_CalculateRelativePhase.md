# Phasor.CalculateRelativePhase Method 
 

Calculates phase φ of voltage relative to current, i.e., angle difference between current and voltage phasor.

**Namespace:**&nbsp;<a href="N_GSF_Units_EE">GSF.Units.EE</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="T_GSF_Units_Angle">Angle</a> CalculateRelativePhase(
	<a href="T_GSF_Units_EE_Phasor">Phasor</a> voltage,
	<a href="T_GSF_Units_EE_Phasor">Phasor</a> current
)
```

**VB**<br />
``` VB
Public Shared Function CalculateRelativePhase ( 
	voltage As <a href="T_GSF_Units_EE_Phasor">Phasor</a>,
	current As <a href="T_GSF_Units_EE_Phasor">Phasor</a>
) As <a href="T_GSF_Units_Angle">Angle</a>
```

**C++**<br />
``` C++
public:
static <a href="T_GSF_Units_Angle">Angle</a> CalculateRelativePhase(
	<a href="T_GSF_Units_EE_Phasor">Phasor</a> voltage, 
	<a href="T_GSF_Units_EE_Phasor">Phasor</a> current
)
```

**F#**<br />
``` F#
static member CalculateRelativePhase : 
        voltage : <a href="T_GSF_Units_EE_Phasor">Phasor</a> * 
        current : <a href="T_GSF_Units_EE_Phasor">Phasor</a> -> <a href="T_GSF_Units_Angle">Angle</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Units.EE.Phasor.CalculateRelativePhase = function(voltage, current);
```


#### Parameters
&nbsp;<dl><dt>voltage</dt><dd>Type: <a href="T_GSF_Units_EE_Phasor">GSF.Units.EE.Phasor</a><br />Voltage phasor.</dd><dt>current</dt><dd>Type: <a href="T_GSF_Units_EE_Phasor">GSF.Units.EE.Phasor</a><br />Current phasor.</dd></dl>

#### Return Value
Type: <a href="T_GSF_Units_Angle">Angle</a><br />Calculated phase of specified *voltage* phasor relative to specified *current* phasor.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>*voltage* and *current* must have proper <a href="F_GSF_Units_EE_Phasor_Type">Type</a>.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Units_EE_Phasor">Phasor Structure</a><br /><a href="N_GSF_Units_EE">GSF.Units.EE Namespace</a><br />