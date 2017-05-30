# Phasor.Subtraction Operator 
 

Returns computed difference of values.

**Namespace:**&nbsp;<a href="N_GSF_Units_EE">GSF.Units.EE</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="T_GSF_Units_EE_Phasor">Phasor</a> operator -(
	<a href="T_GSF_Units_EE_Phasor">Phasor</a> phasor1,
	<a href="T_GSF_Units_EE_Phasor">Phasor</a> phasor2
)
```

**VB**<br />
``` VB
Public Shared Operator - ( 
	phasor1 As <a href="T_GSF_Units_EE_Phasor">Phasor</a>,
	phasor2 As <a href="T_GSF_Units_EE_Phasor">Phasor</a>
) As <a href="T_GSF_Units_EE_Phasor">Phasor</a>
```

**C++**<br />
``` C++
public:
static <a href="T_GSF_Units_EE_Phasor">Phasor</a> operator -(
	<a href="T_GSF_Units_EE_Phasor">Phasor</a> phasor1, 
	<a href="T_GSF_Units_EE_Phasor">Phasor</a> phasor2
)
```

**F#**<br />
``` F#
static let inline (-)
        phasor1 : <a href="T_GSF_Units_EE_Phasor">Phasor</a> * 
        phasor2 : <a href="T_GSF_Units_EE_Phasor">Phasor</a>  : <a href="T_GSF_Units_EE_Phasor">Phasor</a>
```

**JavaScript**<br />
``` JavaScript

```


#### Parameters
&nbsp;<dl><dt>phasor1</dt><dd>Type: <a href="T_GSF_Units_EE_Phasor">GSF.Units.EE.Phasor</a><br />Left hand operand.</dd><dt>phasor2</dt><dd>Type: <a href="T_GSF_Units_EE_Phasor">GSF.Units.EE.Phasor</a><br />Right hand operand.</dd></dl>

#### Return Value
Type: <a href="T_GSF_Units_EE_Phasor">Phasor</a><br />ComplexNumber representing the result of the subtraction operation.

## Remarks
Resultant phasor will have <a href="F_GSF_Units_EE_Phasor_Type">Type</a> of left hand operand, *phasor1*.

## See Also


#### Reference
<a href="T_GSF_Units_EE_Phasor">Phasor Structure</a><br /><a href="N_GSF_Units_EE">GSF.Units.EE Namespace</a><br />