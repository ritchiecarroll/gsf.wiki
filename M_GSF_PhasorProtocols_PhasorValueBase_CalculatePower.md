# PhasorValueBase.CalculatePower Method 
 

Calculates watts from imaginary and real components of a voltage and current phasor.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="T_GSF_Units_Power">Power</a> CalculatePower(
	<a href="T_GSF_PhasorProtocols_IPhasorValue">IPhasorValue</a> voltage,
	<a href="T_GSF_PhasorProtocols_IPhasorValue">IPhasorValue</a> current
)
```

**VB**<br />
``` VB
Public Shared Function CalculatePower ( 
	voltage As <a href="T_GSF_PhasorProtocols_IPhasorValue">IPhasorValue</a>,
	current As <a href="T_GSF_PhasorProtocols_IPhasorValue">IPhasorValue</a>
) As <a href="T_GSF_Units_Power">Power</a>
```

**C++**<br />
``` C++
public:
static <a href="T_GSF_Units_Power">Power</a> CalculatePower(
	<a href="T_GSF_PhasorProtocols_IPhasorValue">IPhasorValue</a>^ voltage, 
	<a href="T_GSF_PhasorProtocols_IPhasorValue">IPhasorValue</a>^ current
)
```

**F#**<br />
``` F#
static member CalculatePower : 
        voltage : <a href="T_GSF_PhasorProtocols_IPhasorValue">IPhasorValue</a> * 
        current : <a href="T_GSF_PhasorProtocols_IPhasorValue">IPhasorValue</a> -> <a href="T_GSF_Units_Power">Power</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.PhasorValueBase.CalculatePower = function(voltage, current);
```


#### Parameters
&nbsp;<dl><dt>voltage</dt><dd>Type: <a href="T_GSF_PhasorProtocols_IPhasorValue">GSF.PhasorProtocols.IPhasorValue</a><br />Voltage phasor.</dd><dt>current</dt><dd>Type: <a href="T_GSF_PhasorProtocols_IPhasorValue">GSF.PhasorProtocols.IPhasorValue</a><br />Current phasor.</dd></dl>

#### Return Value
Type: <a href="T_GSF_Units_Power">Power</a><br />Calculated watts from imaginary and real components of specified *voltage* and *current* phasors.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*voltage* and *current* must not be null.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_PhasorValueBase">PhasorValueBase Class</a><br /><a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />